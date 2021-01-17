Similar to CPUs, operation of GPUs requires many different levels and types of memory.
However, unlike most CPUs, the GPU programming models gives the user much more explicit control
on the type of memory to use for different storage in order to achieve maximum performance.

We will most likely make use of more than one kind of memory in the final program,
but on this page, we'll focus only on the global memory.
We would like to measure the maximum bandwidth, as well as the way to achieve it,
to pass data around between different kernels and between kernels and the host memory.
Even for the global memory though, there is the distinction beteen
device (i.e. on the graphic card) and host (i.e. system RAM) memory for a discrete GPU.
For the kernel-to-kernel communication, we will certainly use the device memory
since no other part of the system needs to access it.
For the kernel-to-host communication though, it might be advantageous to use host memory
that is mapped to the device to allow the GPU to directly write the result to the final location
without additional copying. This is something that we can potentially control
with the host pointer when creating the OpenCL buffer
so we should test a few different options there.
It's also worth nothing that depending on the setup,
the AWG driver might also want to make the buffer accessible to the AWG card.
It's unclear if doing so in both the AWG and GPU driver may cause any conflict
so even if using device-mapped host memory give us the best performance
for writing back to the main memory, we should still benchmark and optimize the other options
in case the optimal choice isn't usable due to driver conflict.

1. We will start with the simplest case and measure the write bandwidth
   from the GPU to the device memory.

    We do this measurement by writing a constant to the memory in the kernel.
    In order to deal with the overhead of scheduling and running kernels,
    we repeat the measurement with different number of buffer size, repetition
    and the amount of memory written per kernel.
    In this first test, all the kernels we scheduled will be writing
    to the same memory buffer in an orderred command queue.
    We may experiment with operating on multiple buffers simultaneously in an out-of-order
    command queue in the future to better match the real usage.

    The full code for the test can be found in [`opencl-write-bandwidth.cpp`](https://github.com/nacs-lab/datastream-test/blob/df1655f83258c8a316587359f9e733b4941c918c/test/opencl/opencl-write-bandwidth.cpp) and the results can be found under [`data/cl-write-bandwidth`](https://github.com/nacs-lab/datastream-test/tree/df1655f83258c8a316587359f9e733b4941c918c/data/cl-write-bandwidth).
    The test results are plotted below.
    The left and the right plots are showing the same data with different x-axis.
    Different lines corresponds to different buffer size in bytes.
    The red dotted line marked the maximum thoughput according to the spec.
    For the Intel integrated GPU, this is the maximum bandwidth of the RAM
    as listed on the CPU spec (Note that this bandwidth is approximately achieved
    from the CPU only using non-temporal stores to the main memory
    and the bandwidth with normal stores the bandwidth is about half of this).
    For the AMD GPU, this number is obtained from
    [Wiki](https://en.wikipedia.org/wiki/Radeon_RX_5000_series).

    1. Intel UHD 530

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/df1655f83258c8a316587359f9e733b4941c918c/imgs/cl-write-bandwidth_intel-gpu-1912.png)

    2. Intel UHD 640

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/df1655f83258c8a316587359f9e733b4941c918c/imgs/cl-write-bandwidth_intel-gpu-9bc4.png)

    3. AMD Radeon RX 5500 XT

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/df1655f83258c8a316587359f9e733b4941c918c/imgs/cl-write-bandwidth_amd-gpu-gfx1012.png)

    For the Intel GPUs, the throughput appears to be lower than the number from the spec
    though it also seems to be more than the CPU bandwidth with normal stores.
    Assuming we are actually writing to the main memory instead of a shared cache,
    I assume this means that the GPU has a weaker memory model than the CPU
    and is able to write to the memory without fetching the cacheline first.
    Apart from some occasional points with large delay
    (not particularly surprising or worrying since these are the GPUs that's running the graphic
    on the corresponding computer), neither the repetition
    nor the amount of data written per kernel has a big effect.
    This makes sense since the throughput for smaller buffer sizes
    appears to be mainly limited by the `12` to `15 us` of per-run overhead.
    The actual memory bandwidth becomes the main limiting factor
    for buffers around `1 MiB`.

    For the AMD GPU, the maximum throughput achieved is extremely closed to the theoretical value.
    [An old OpenCL optimization guide](http://developer.amd.com/wordpress/media/2013/12/AMD_OpenCL_Programming_Optimization_Guide2.pdf)
    from AMD seems to suggest that (page 1-6, Table 1.1) the write bandwidth is supposed to be
    half that of read bandwidth to the GPU memory.
    I assume AMD either fixed/improved their write pathway to achieve
    equal read and write bandwidth or the quoted number is for write
    and the read bandwidth is even higher (this would make some sense since
    it is really hard to do any useful work on a GPU without writing to a lot of memory...).
    The `20 ps` of per-kernel overhead we measured
    also doesn't seem to be too much a limitation since the memory write per kernel
    does not seem to matter very much.
    For small buffer sizes, the achieved throughput is pretty similar to what we expect
    from the overhead of scheduling a kernel run although the dependency
    on the repetition count is a little weaker and noisier than what I expected.
    What is interesting, however, is that the throughput achieved a local maximum
    for buffer size of `0.5 MiB` before it dips down slightly and proceed further.
    According to some sources, this is the size of the `L1` cache on the GPU
    and it may also be some threshold in the driver regarding buffer allocation.
    In any case, the throughput for buffer size of `1 MiB` and up
    seems to have a clearer and cleaner dependency on the repitition count,
    which suggests that a buffer above this threshold incurs
    a large one time overhead in the command queue.
    In fact, the results fits quite well with such a model
    ![Fit](https://github.com/nacs-lab/datastream-test/blob/df1655f83258c8a316587359f9e733b4941c918c/imgs/cl-write-bandwidth_amd-gpu-gfx1012-large_buff.png)
    which suggests that the bandwidth is `231.6(30) GB/s`,
    the initial fixed cost is `2.199(85) ms`
    and the fixed cost per run (repitition) is `8.35 (78) us`.
    I'm not sure where all these overhead comes from though the initial cost
    make me suspect that the driver is doing something.
    Maybe we can test with by always allocating the buffer of the same size/large enough size
    and maybe also try `CL_MEM_HOST_NO_ACCESS` to give the driver more hint.
    The overhead also means that we need to do a lot of work per run
    in order not to be limited by these. It’ll be interesting to see if we can
    Achieve a similar effect by schedule multiple kernels to run simultaneously.

2. So next let's check if the memory types changes the performance.

    The variables I can find to change are:

    1. Host access of the buffer. The types that we'll test are

        Read write (RW), read only (RO) and no access (NX).

    2. Host pointer (shown as Host Ptr in the plot titles).

        We will only test this with read write host access
        since thats the only one that makes sense...

    3. Device access of the buffer. Of course we need write access from the device
       so the two types to test are read write (RW) and write only (WO).

    4. Buffer sizes

        In additional to only allocating the size we need,
        we'll also test when we always allocate at least `4 MiB` and `32 MiB` of memory.

    This time we have repeated the measurements many times for the same parameter.
    The dots show the directly measured data whereas
    the lines show the averaged values.
    We use the same line styles and colors as the tests above.

    The full code for the test can be found in [`opencl-write-bandwidth-mem-type.cpp`](https://github.com/nacs-lab/datastream-test/blob/48c9d7612525e29350b7cd59a7f300aa891d7956/test/opencl/opencl-write-bandwidth-mem-type.cpp) and the results can be found under [`data/cl-write-bandwidth-mem-type`](https://github.com/nacs-lab/datastream-test/tree/48c9d7612525e29350b7cd59a7f300aa891d7956/data/cl-write-bandwidth-mem-type).
    The test results are plotted below.

    1. Intel UHD 530

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/48c9d7612525e29350b7cd59a7f300aa891d7956/imgs/cl-write-bandwidth-mem-type_intel-gpu-1912.png)

    2. Intel UHD 640

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/48c9d7612525e29350b7cd59a7f300aa891d7956/imgs/cl-write-bandwidth-mem-type_intel-gpu-9bc4.png)

    3. AMD Radeon RX 5500 XT

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/48c9d7612525e29350b7cd59a7f300aa891d7956/imgs/cl-write-bandwidth-mem-type_amd-gpu-gfx1012.png)

    On the Intel GPUs, it seems that nothing other than the memory written per run
    has any effect. This is probably not very surprising (given what we've seen above)
    since they don't have their own memory and directly use the system one.
    It's exactly the same type of memory no matter what properties we request.

    Things are a bit more intersting on the AMD discrete GPU.
    First thing to note is that the buffer allocation size
    has absolutely no effect on the performance...
    On one hand this is good that we don't need to play tricks with the allocation size
    to convince the driver to do the right thing. On the other hand though,
    we still have no idea where the one time overhead come from
    when a run touches `1 MiB` of memory or more...
    The effect we've observed above seems to be pretty stable and we can see that
    in all the plots for different buffer allocation sizes
    and device or host read/write permissions.
    The only exception (and in fact the only ones showing something different
    from the measurements above) is the buffer with host pointer allocated.
    For small buffer sizes (which I assume is the `L1` size on the GPU)
    the throughput remains similar to other ones.
    However, for larger sizes, the throughput becomes saturated at about `7 GiB/s`,
    which is the bandwidth we expect from the PCIe 3.0 x8 on the card,
    so it seems that requiring a host pointer puts the buffer in the system memory
    and the GPU will directly write to that memory.

3. Concurrent read/write

    From the previous two tests, it's clear that the only limitation we've found so far
    is the requirement of having enough parallelism in order to hide some fixed cost.
    However, the buffer size/memory touched per run required is on the order of
    `MiB`s which is somewhat larger than we would like for latency concern,
    i.e. we do not want to generate too much data ahead of time in certain cases
    so that we can make update to the output without too much delay.
    Although we probably don't need the full bandwidth to the memory
    by putting more computations in a single kernel, it'll still be interesting to know
    if we can reduce the cost by scheduling more kernels in parallel in an out-of-order queue.
    By doing this, we can figure out if the performance is a function of the memory per run
    or the total number of the work that the GPU can work on simutaniously.
    I assume scheduling more works like this can take advantage of the hardware scheduler
    on the GPU although if any overhead is caused by the host/driver side
    there will be minimal effect.
    If this does not work, we might need to play with some tricks
    to do the job of multiple kernels in a single one with branches
    (we might need to do something like this anyway and we need to be careful
    not to create divergent branches).

    Instead of only testing the write, we'll also measure the bandwidth
    when we are doing reading and writing at the same time.
    The kernel we use will simply copy one buffer to the other and back.
    We'll use event to make each kernel to depend on the previous kernel that
    operated on the same buffer. For testing of concurrent read/write,
    we'll create multiple pairs of buffers with their independent dependency chain
    so that in principle one kernel from each dependency chain could run at any given time.

    The full code for the test can be found in [`opencl-parallel-rw.cpp`](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/test/opencl/opencl-parallel-rw.cpp) and the results can be found under [`data/cl-parallel-rw`](https://github.com/nacs-lab/datastream-test/tree/bb92654ba15b388ececeb2f67e59bddedf22c5dc/data/cl-parallel-rw).
    The test results are plotted below.

    The stream numbers below refers to the number of independent dependency chains that
    can in priciple be run simultaneously.
    The data are plotted similar to the previous measurement
    and with the same color and line styles
    where the dots show the directly measured data and
    the lines show the averaged values.
    Since the memory access count and the total memory size are now also affected
    by the number of streams, the buffer sizes and the performance needs to be interpret
    slightly different in this case.
    The size in the legend still refers to the size in bytes of each buffer
    and `4` times the global size for each `enqueueNDRangeKernel` call,
    but the total buffer size is this multiplied by two and the stream number
    since we are copying back and forth between two buffers on each stream.
    Additionally, the throughput plotted is the total throughput on all stream
    and the throughput achieved on each stream is lower than this value.
    In additional to the red dotted line showing the maximum throughput from the spec
    a green dotted line shows half this value in order to account for the simultaneous
    read and write taking about twice the bandwidth.

    1. Intel UHD 530

        Throughput as a function of repitition for different stream numbers.

        ![Performance for different stream numbers](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/imgs/cl-parallel-rw_intel-gpu-1912_nrep.png)

        Throughput as a function of stream numbers for different repititions.

        ![Performance for different repitition numbers](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/imgs/cl-parallel-rw_intel-gpu-1912_nstream.png)

    2. Intel UHD 640

        Throughput as a function of repitition for different stream numbers.

        ![Performance for different stream numbers](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/imgs/cl-parallel-rw_intel-gpu-9bc4_nrep.png)

        Throughput as a function of stream numbers for different repititions.

        ![Performance for different repitition numbers](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/imgs/cl-parallel-rw_intel-gpu-9bc4_nstream.png)

    3. AMD Radeon RX 5500 XT

        Throughput as a function of repitition for different stream numbers.

        ![Performance for different stream numbers](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/imgs/cl-parallel-rw_amd-gpu-gfx1012_nrep.png)

        Throughput as a function of stream numbers for different repititions.

        ![Performance for different repitition numbers](https://github.com/nacs-lab/datastream-test/blob/bb92654ba15b388ececeb2f67e59bddedf22c5dc/imgs/cl-parallel-rw_amd-gpu-gfx1012_nstream.png)


    Being mainly limited by the scheduling overhead (or that the driver isn't scheduling
    the kernels to run concurrently), the Intel GPU does not seem to benefit
    much from having multiple streams. If anything, the only effect seems to be
    the drop in performance when the total buffer sizes exceed the `L3` cache size.

    Things are again more interesting on the AMD GPU.
    To start with, there is definately a dependency on the stream number from the second plot,
    which is good. Also not perfect, the points with twice the stream number
    is fairly closed to the performance using twice the buffer size.
    This suggests that this overhead indeed seems to be related to the memory access
    on the GPU and can be hidden by the GPU scheduler when enough work is given.
    It is still somewhat strange that there's a one time cost (or latency) of about `2 ms`
    when we are accessing enough memory (It's not strange that there is such a cost
    but I would expect a smaller one). It might be worth measuring the latency somehow
    to see if that is indeed the issue. Such a measurement would also be useful
    later to figure out what's the delay between when we schedule some data to be generated
    and when we get the final result.

    Confirming this gives us much more scheduling flexibility and can help us
    increase the parallelism we can express to the GPU within each time frame.
    This should help us get higher performance and lower latency
    though it does also mean that we have much more options to test later...

4. Latency test

    Next let's see if we can observe the `2 ms` in the latency.
    We'll run the same kernel as the last test and we'll record the time
    when we enqueued the kernel, and when we recieved `CL_SUBMITTED`, `CL_RUNNING`
    and `CL_COMPLETE` events. The implementation of these event callbacks are
    going to be driver dependent so it might be hard to interpret
    but let's see if we can observe any jump in the timing.

    The full code for the test can be found in [`opencl-rw-latency.cpp`](https://github.com/nacs-lab/datastream-test/blob/3f9a8ad3403f859d9bd41582ccad9c79c99e0088/test/opencl/opencl-rw-latency.cpp) and the results can be found under [`data/cl-rw-latency`](https://github.com/nacs-lab/datastream-test/tree/3f9a8ad3403f859d9bd41582ccad9c79c99e0088/data/cl-rw-latency).
    The test results are plotted below.

    Each lines in the plot below corresponds to different number of
    independent dependency chains. All the times shown are the difference between
    two events averaged over the repititions on the same dependency chains
    after removing the first 1/8 and the last 1/16 of the samples,
    e.g. time between queue time and complete time for the same data
    or the difference between complete time and the start time for the next kernel
    that depends on this kernel.
    "Queue Rate" and "Complete Rate" shows the average time between queueing/completion
    of consecutive runs in the same dependency chain.
    "Queue -> Submit", "Submit -> Start" and "Start -> Complete"
    shows the average time between queueing, submission, starting and completion
    for the same run whereas "Complete -> Next Queue", "Complete -> Next Submit"
    and "Complete -> Next Start" shows the time it takes from the completion of one run
    to the queueing, submission or starting of the next run in the same dependency chain.
    For the "Complete Rate" plot, the dashed line corresponds to the expected time
    given the maximum bandwidth to memory (corresponds to the green dotted lines
    in the plots for the previous test).

    1. Intel UHD 530

        ![Timing](https://github.com/nacs-lab/datastream-test/blob/3f9a8ad3403f859d9bd41582ccad9c79c99e0088/imgs/cl-rw-latency_intel-gpu-1912.png)

    2. Intel UHD 640

        ![Timing](https://github.com/nacs-lab/datastream-test/blob/3f9a8ad3403f859d9bd41582ccad9c79c99e0088/imgs/cl-rw-latency_intel-gpu-9bc4.png)

    3. AMD Radeon RX 5500 XT

        ![Timing](https://github.com/nacs-lab/datastream-test/blob/3f9a8ad3403f859d9bd41582ccad9c79c99e0088/imgs/cl-rw-latency_amd-gpu-gfx1012.png)

    Overall, I'm not really seeing much of what I was hoping to see =( ...
    For the Intel GPU, it seems that queueing is blocked by the completion
    leading to a queueing rate that is very similar to that of completion.
    Also, submission and completion essentially always happens at the same time
    so I assume the driver doesn't really bother to get any of these events from the hardware.
    The "Queue -> Submit" plot is the most interesting one.
    For large buffer sizes (therefore large global work size)
    the time is almost independent of the number of concurrent dependency chains
    and is linear in the buffer size.
    I assume this is the time it takes to **empty** the hardware work queue.
    Since it is linear, it seems that the work queue can fit a fixed number of works
    no matter the size of the work (up to our maximum size of `1024^2` at least)
    (for example, if the driver split up a larger work into
    multiple smaller works it should occupy more space in the queue and therefore reduce
    the number of items in the queue and reduce the time it takes to empty the queue).
    This time deviates from a simple linear scaling for smaller sizes
    first due to the improvement in performance from works that fits in the L3 cache
    and the for even smaller sizes drops down further when the CPU/driver/shceduling
    overhead becomes more important and the queuing isn't able to keep up with the completion
    of the kernels.

    On the AMD GPU, there seems to be a host side software queue that can fit as many items
    as the user wants since the queuing rate is very high and essentially doesn't depend on
    the buffer size (isn't blocked by the completion).
    All the plots with queueing time are essentially useless because of this.
    The time measured between start and completion is also basically negligible
    so the only events that matters is the submission and the start/completion.
    The time between the submission and start seems to match the time between completions
    over the number of concurrent dependency chains which suggests that each kernel
    always runs one by one without overlap. This is confirmed by short time between
    completion and the next submission for a single chain.
    What's unexpected is that there isn't anything that can explain the `2 ms` delay
    and there's also no drop in peformance above `512 KiB`
    (in fact, the single chain `256 KiB` point seems to be worse than others).
    This seems to be caused by a lower performance for the smaller buffer sizes
    which might be caused by the event callback?
    There also seems to be a decrease in performance for the largest buffer size
    which shows up in most of the plots this time but didn't happen before AFAICT.

Since we may want to use event callbacks to schedule new work
and to figure out when we can pass on new data to the output card,
let's check [how much overhead they have](OpenCL-Event-Callback-Overhead) next.
