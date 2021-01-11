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

    The full code for the test can be found in [`opencl-write-bandwidth.cpp`](https://github.com/nacs-lab/datastream-test/blob/a31e1c8d5a5cba526083c5c00d1369cf314cfa65/test/opencl/opencl-write-bandwidth.cpp) and the results can be found under [`data/cl-write-bandwidth`](https://github.com/nacs-lab/datastream-test/tree/a31e1c8d5a5cba526083c5c00d1369cf314cfa65/data/cl-write-bandwidth).

    1. Intel UHD 530

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/a31e1c8d5a5cba526083c5c00d1369cf314cfa65/imgs/cl-write-bandwidth_intel-gpu-1912.png)

    2. Intel UHD 640

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/a31e1c8d5a5cba526083c5c00d1369cf314cfa65/imgs/cl-write-bandwidth_intel-gpu-9bc4.png)

    3. AMD Radeon RX 5500 XT

        ![Performance](https://github.com/nacs-lab/datastream-test/blob/a31e1c8d5a5cba526083c5c00d1369cf314cfa65/imgs/cl-write-bandwidth_amd-gpu-gfx1012.png)
