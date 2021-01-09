The GPUs can easily have much higher computational powers than the CPU
making it suitable for generating the large amount of data we need to feed the AWG.
There are, however, many challenges due to the difference between the CPU and the GPU.
Fundamentally, the two issues are that,

1. The GPUs are designed for doing massively parallelized computation.

    This (at the moment at least) necessitates a fairly different programming model
    from what is typically used on the CPU.
    Together with the general lack of hardware support for certain features
    like code loading, linking or function pointers,
    the way we manage channels needs to be very different when running on the GPU.

2. The GPUs are distinct hardware.

    This is the whole point of having GPUs, instead of, say instruction set extensions
    like AVX512 or SVE for doing parallel computation.
    Because of this, starting a work on the GPU will have much longer latency
    compared to doing so on the CPU.
    Moreover, most high performance GPUs are discrete ones connected to the computer
    via PCIe bus (integrated ones typically don't have comparable performance
    at least partially due to power consumption and heat generation),
    the data must be moved across the PCIe bus which further increase the latency
    and needs to be managed more carefully.

In terms of the decisions we need to make that are directly related to our goal,

1. We need to decide what computation we'd like to do on the GPU.

    Of course the generation of the sine waves must be on the GPU
    since this is the whole point so the question is really
    if we want to compute the parameters for the sine waves on the GPU or the CPU.
    Doing this on the CPU has the advantage of more flexibility in this part of the code
    that we need to do custom code generation and also having a relatively high
    double precision floating point performance (see below).
    However, this requires sending a large amount of data
    (proportional to the computation done on the GPU) from the CPU to the GPU
    which can severely limit the throughput due to the low PCIe bandwidth.

    Because of this, in order to make full use of the GPU during a ramp,
    we must generate the parameters for the sine wave on the GPU.
    This requires us to generate code for the GPU from our ramp function.
    Moreover, we do this on the CPU by passing ramp functions as function pointers
    to the already-compiled sine wave functions, which is not possible on the GPU.
    Therefore, we have to link or compile the ramp functions with the sine wave functions.
    Function pointer is also used on the CPU to allocate channels to different workers
    in a flexible way and this also has to be done differently on the GPU.
    Thankfully, we know ahead of time all the ramp functions that we'll need
    so we can essentially compile all the ramp functions together
    and use a big switch statement to select the one to use at runtime.

    For the same reason, the summing of the sine waves that are calculated on the GPU
    should also be done on the GPU itself.
    This makes sure that we only need a single data stream from the GPU
    to the CPU/main memory and this should not limit our throughput.

2. Selection of API.

    The APIs for doing general purpose computing on the GPU is a bit of a mess thanks to
    NVIDIA's attempt at vendor locking everyone who uses their hardware.
    The cross-platform API for this is OpenCL which is well supported by both Intel and AMD
    but not NVIDIA. In particular, the NVIDIA OpenCL driver does not currently (Jan. 2021)
    OpenCL 2.0. It also seems that no one apart from Intel supports SPIR-V
    which is the vendor neutral intermediate representation for OpenCL 2.0.
    which makes it difficult to do custom code generation.
    Both NVIDIA and AMD do have their lower level APIs and (virtual) instruction sets
    which should provide all the functions we need
    but we must write code for each vendor separately.

    Other supposedly vendor neutral APIs also exist like SYCL, HSA, oneAPI etc
    but they are either OpenCL based (therefore basically have the same constraints)
    or aren't supported by NVIDIA (surprise), and are generally less mature
    in terms of stability and vendor support than OpenCL at the moment.

    Despite all these, we'll likely start with OpenCL.
    Apart from the code generation which we only need in the real code,
    all drivers should support all the other functions we need.
    We simply need to write all the code in terms of OpenCL C code as strings
    which is what we prefer during testing anyway.
    After that, we'll need to figure out how the code general can work
    and hopefully LLVM + the open source ROCm stack can make this reasonably
    easy to do on AMDGPU. NVIDIA GPU support could be added in a similar way
    using the LLVM NVPTX backend.
    Hopefully we can keep using the OpenCL API to manage the buffers, kernels
    and the command queue.

3. Selection of GPU.

    While there are quite a few vendors for GPU
    (ARM, Qualcomm, PowerVR and Apple are some examples that most people won't
    think about very often), given the accessibility of the hardware
    and the performance requirement the only real options we have right now
    are NVIDIA and AMD. Intel's Xe HP looks promising but won't be available
    until much later (which is according to Intel's own roadmap
    and we all know what happens to Intel's ever growing number of Lake processors).
    Nevertheless, this is another reason to make sure we are not locked to a single vendor
    from the start and our OpenCL version should have no problem supporting
    the Intel dGPU when it finally comes out.

    I'll start with AMD GPU for two reasons.

    1. This is what I have right now... My laptop does have a NVIDIA GPU
       but it's currently broken...

    2. It has better double precision performance.

        Most of the consumer GPUs are designed for gamers
        and also for machine learning applications these days.
        Both of these need relatively low precision,
        either single or half (including BF16).
        Because of this most consumer GPUs are only optimized for no more than
        single precision computation. Any GPUs that have good double precision support
        are considered high end and are mostly designed for HPC applications
        (where people care less about the acquisition cost).
        Moreover, vendors artificially limit the double precision throughput
        on their consumer GPUs so that they can force the HPC users
        to buy the much more expensive cards.

        Although the sine wave generation is done using single precision,
        the parameter computation is currently defined to be done using double precision
        since that's what matlab does by default.
        We could in principle relax this requirement (maybe in an opt-in way)
        but it would still be good to have better double precision performance.
        In this regard, the AMD consumer GPUs seem to have better double precision performance
        than the NVIDIA ones (1/16 vs 1/32 of single precision performance).
        AMD also has Radeon VII which offers a double precision performance 1/4 that of
        single precision which seems to be the best match for our use.

        I'll likely do my tests on a Radeon RX 5500 XT that I got for `<$200`
        and switch to Radeon VII if it works out.

4. Buffer and channel management.

    Since basically all the computation will be done on the GPU,
    the CPU's job is basically to tell the GPU what to do.
    This involves managing the dependencies between the computation,
    e.g. summing the computation with another one requires the previous computation to finish,
    and the computation of a later time requires the phase calculation from previous times,
    and assigning channels to works.
    I am not yet sure if the best option is to have each kernel work on only a single channel
    or is it better to let each kernel work on more than one channel
    to reduce the memory consumption and save some memory bandwidth.
    The size of the buffer for each kernel run also needs to be managed.
    With most of the previous decisions already made at this point,
    this is the main area we need performance testing.

To summarize, what we will need to write code/test are,

1. Memory/PCIe bandwidth

    To verify that the PCIe bandwidth is a limitation
    and to check if we have better bandwidth when using buffers that stays on the GPU.

2. Using different OpenCL buffer types

    Host pointer, map buffer, normal read/write of buffer etc.

3. Latency of computation

    Both when the result needs to be sent back to the host/CPU/main memory,
    and when a second kernel is queued to consume the result on the GPU.

4. [Throughput of sine function computation](OpenCL-sin-Performance)

5. Generating the parameters and accumulating phase on the GPU

    I don't expect simple sine function computation to be too hard on the GPU.
    However, since the phase generation creates dependency between runs
    the implementation of parameter and phase calculation will affect
    buffer management so we need to work this out.

6. Generating different number of channels in a single kernel

7. Buffer management

    Size and dependency management.

We may or may not do tests in this order and there may be more tests
(and certainly more details) to be added.
