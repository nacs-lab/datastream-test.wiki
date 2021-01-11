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
