We can measure the performance of the computation on the CPU in order to get a reference for what the performance should be when we have multiple threads.

1. We first do this with no memory access

    This is done using the kernels (`*::calc_dry`) in [`helpers/cpu_kernel.h`](https://github.com/nacs-lab/datastream-test/blob/47f4417fd1c92a0485dc8f686510f0616fdf56b5/helpers/cpu_kernel.h)
    The test itself is in [`cpu-single-thread-dry.cpp`](https://github.com/nacs-lab/datastream-test/blob/47f4417fd1c92a0485dc8f686510f0616fdf56b5/test/cpu/cpu-single-thread-dry.cpp)
