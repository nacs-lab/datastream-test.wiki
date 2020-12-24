For the AWG (and also software radio) we need to compute a lot of sine functions to generate the data in real time. Based on the computation power of the hardware, we should be able to generate for ~100 channels on the CPU (currently an Intel Core i9-7900X). However, it is not trivial to make full use of this computational power and the code needs to be highly optimized to make sure we are not hitting bottleneck elsewhere, e.g. thread synchronization or memory bandwidth/latency. Moreover, we can also use GPUs to accelerate this further, with a modern one in the $300-800 range having enough computational power to generate hundreds of traps. This adds even more options and challenges to the code. In this repo, we'll explore a few different options to use the CPU and the GPU at the same time in order to achieve maximum performance.

The pages in this wiki will describe each of the measurements done, the motivation, the hardware used and the conclusion. I am planning to write this on the go as I do each tests. Because of this, there is a high chance that some of the conclusion I made will be incomplete or incorrect. However, I would still like to order these tests in chronological order but I'll add references if a future tests invalidate part of an earlier page. All the pages related to this initial testing will be stored under `Tests1` in the git repo for the wiki.

Note: `lscpu` since version 2.34 ([commit](https://github.com/karelzak/util-linux/commit/e5f721132ec8b8c933a396d8dcb3efcb67854f13)) reports the **total** cache size for each level and type
rather than the size for each piece. In particular, Ubuntu 18.04 is using the old version
whereas Arch Linux is of course using the latest.
Be careful when interpreting the output.

1. [Single thread performance on CPU](Single-Thread-CPU-Performance)

2. [Ring buffer between two threads](Ring-Buffer-Between-Two-Threads)
