We can measure the performance of the computation on the CPU in order to get a reference for what the performance should be when we have multiple threads.

1. We first do this with no memory access

    This is done using the kernels (`*::calc_dry`) in [`helpers/cpu_kernel.h`](https://github.com/nacs-lab/datastream-test/blob/3d87056bdc8517572fac02afd76967e416acbc2e/helpers/cpu_kernel.h)
    The test itself is in [`cpu-single-thread-dry.cpp`](https://github.com/nacs-lab/datastream-test/blob/3d87056bdc8517572fac02afd76967e416acbc2e/test/cpu/cpu-single-thread-dry.cpp)

    1. Intel Core i9-10885H

        CPU frequency governor: powersave

        Kernel: AVX2

        Compiler: GCC 10.2.0

        Kernel disassembly (with dependency chain depth labeled):

        ```asm
        0x1b08:   vmulps %ymm1,%ymm0,%ymm3 ; 1
        0x1b0c:   vcvtps2dq %ymm3,%ymm5 ; 2
        0x1b10:   vcvtdq2ps %ymm5,%ymm4 ; 3
        0x1b14:   vsubps %ymm4,%ymm3,%ymm3 ; 4
        0x1b18:   vpslld $0x1f,%ymm5,%ymm4 ; 3
        0x1b1d:   vmulps %ymm3,%ymm3,%ymm6 ; 5
        0x1b21:   vpxor  %ymm3,%ymm4,%ymm4 ; 5
        0x1b25:   vmovaps %ymm6,%ymm3 ; 5* (assume the move is free)
        0x1b29:   vfmadd132ps %ymm9,%ymm8,%ymm3 ; 6
        0x1b2e:   vfmadd132ps %ymm6,%ymm7,%ymm3 ; 7
        0x1b33:   vmulps %ymm4,%ymm6,%ymm6 ; 6
        0x1b37:   vfmadd132ps %ymm6,%ymm4,%ymm3 ; 8
        0x1b3c:   vmulps %ymm3,%ymm2,%ymm3 ; 9
        0x1b40:   add    $0x1,%rax
        0x1b44:   cmp    %rax,%rsi
        0x1b47:   jne    0x1b08
        ```

        Calculating `2^35` elements in total,
        each element takes `0.216` ns, `2.00` insts and `0.772` cycles
        as measured in the program.
        This corresponds to a frequency of `3.57` GHz and an IPC of `2.59`.
        Within each loop, there are `13` AVX/AVX2 instructions
        (including a `vpxor` which has a higher throughput and a `vmovaps` which is likely free)
        which forms a long dependency chain and
        each iteration takes approximately `6.18` cycles to execute which is pretty good
        given that there are only two floating point vector ALU per core.

    2. Intel Core i7-6700K

        CPU frequency governor: powersave

        Kernel: AVX2

        Compiler: GCC 10.2.0

        Kernel: same as machine 1

        Calculating `2^35` elements in total,
        each element takes `0.190` ns, `2.00` insts and `0.780` cycles
        as measured in the program.
        This corresponds to a frequency of `4.11` GHz and an IPC of `2.56`.
        Each loop iteration is the same as machine 1
        but it takes a slightly longer `6.24` cycles compared to i9-10885H.

    3. Intel Core i9-7900X

        CPU frequency governor: performance

        Kernel: AVX512

        Compiler: GCC 7.5.0

        Kernel disassembly (with dependency chain depth labeled):

        ```asm
        0x18b0:   vmulps %zmm1,%zmm0,%zmm3 ; 1
        0x18b6:   vcvtps2dq %zmm3,%zmm5 ; 2
        0x18bc:   vcvtdq2ps %zmm5,%zmm4 ; 3
        0x18c2:   vsubps %zmm4,%zmm3,%zmm3 ; 4
        0x18c8:   vpslld $0x1f,%zmm5,%zmm4 ; 3
        0x18cf:   vmulps %zmm3,%zmm3,%zmm6 ; 5
        0x18d5:   vpxorq %zmm3,%zmm4,%zmm4 ; 5
        0x18db:   vmovaps %zmm6,%zmm3 ; 5* (assume the move is free)
        0x18e1:   vfmadd132ps %zmm9,%zmm8,%zmm3 ; 6
        0x18e7:   vfmadd132ps %zmm6,%zmm7,%zmm3 ; 7
        0x18ed:   vmulps %zmm4,%zmm6,%zmm6 ; 6
        0x18f3:   vfmadd132ps %zmm6,%zmm4,%zmm3 ; 8
        0x18f9:   vmulps %zmm2,%zmm3,%zmm3 ; 9
        0x18ff:   add    $0x1,%rax
        0x1903:   cmp    %rax,%rsi
        0x1906:   jne    0x18b0
        ```

        Calculating `2^36` elements in total,
        each element takes `0.104` ns, `1.00` insts and `0.415` cycles
        as measured in the program.
        This corresponds to a frequency of `3.99` GHz and an IPC of `2.41`.
        The loop body is also the same as previous ones
        except for the change from `ymm`s to `zmm`s.
        Each iteration takes approximately `6.64` cycles to execute
        which is slightly worse still than the i7-6700K but is still pretty good.

    Other than the obvious frequency difference and the vector width,
    the loop body has exactly the same (kind and number of) instructions on each machine,
    thanks to an optimization inspired by clang (i.e. using a shift to generate the mask,
    instead of using compare). Each new generation of \*Lake processor
    does seem to get slightly better at increasing the IPC.

    Based on the limitation from execution port, I believe each iteration
    should take at least `5.5` cycles (the `11` more expensive AVX/AVX2/AVX512 instructions
    needs to fight for the two execution ports).
    The difference between the observed timing and this limit is probably related to
    the throughput of the most expensive FMA instructions and the long dependency chain.
    We can potentially break down the dependency chain by changing how the polynomial is evaluated
    but I'm happy enough for now. (If this is the only limit we hit
    we should be able to generate about `134` traps on the i9-7900X).

2. Next, we'll do this while writing the results to memory.
   We'll test a few different buffer sizes that fits into different level of caches
   and monitor the cache reference/miss performance counter at the same time.
   We'll also test both normal stores and non-temporal stores to see if there's a difference
   between the achievable bandwidth.

    We tested using the following buffer sizes: `4 KiB`, `0.5 MiB`, `4 MiB` and `64 MiB`.
    On all three of the machine we tested, these covers all four possible cases
    with respect to fitting in the 3 different level of caches.

    1. Intel Core i9-10885H

        L1d: 256 KiB

        L2: 2 MiB

        L3: 16 MiB

        1. Normal stores

            The instructions per element is `2.375`
            (i.e. `3` extra instructions per loop iteration for store and address computation,
            not particularly efficient but OK, see below).
            The version with a very small buffer has a slightly higher instruction count
            due to the large amount of iteration in the outer loop.

            For a buffer size of `4 KiB`, which is much smaller than `L1d` cache,
            there is no cache references or misses recorded.
            The performance is affected slightly by the higher instruction count
            with each elements costing `0.230` ns, `2.382` instructions and `0.823` cycles
            on average (IPC: `2.89`).

            For a `0.5 MiB` buffer, which should be in `L2` cache,
            there are `0.133` cache references per element (or `0.106` per loop iteration)
            but no cache misses.
            This somewhat disagrees with the document for `PERF_COUNT_HW_CACHE_REFERENCES`
            (in `perf_event_open(2)`) which states that this is usually
            the "Last Level Cache accesses" since we should not be hitting the `L3` just yet
            (of course it does say this is CPU dependent).
            With fewer instructions, this actually achieved the best performance
            among the sizes tested with each elements costing `0.225` ns,
            `2.375` instructions and `0.806` cycles (IPC: `2.95`).

            The `4 MiB` buffer is very similar to the `0.5 MiB` one,
            with the cache references increased to `0.144` per element (or `1.15` per iteration).
            The cache miss rate is still very low (`< 1 %`) but is now significantly non-zero.
            Since we are now in the `L3` cache I assume the cache miss is caused by
            competition with other cores and processes on the machine.
            The cost per element is `0.230` ns, `2.375` instructions and `0.823` cycles
            (IPC: `2.89`) so there appears to be a small cost due to memory access at this size.

            Finally, the `64 MiB` buffer is larger than the `L3` cache.
            The cache references increased to `0.151` per element (or `1.21` per iteration)
            and the cache miss is `0.0836` per element (or `55.3 %` cache miss rate).
            This observation appears to agree with the document that the cache miss rate
            is with respect to the LLC.
            The cost per element is `0.253` ns, `2.375` instructions and `0.900` cycles
            (IPC: `2.64`). Compared to the `0.5 MiB` buffer,
            the cost per store appears to be about `0.75` cycle.
            (It's also about `1.12` cycle per cache miss but I'm not sure if that's meaningful).
            The maximum main memory bandwidth we achieved is about `15.8 GiB/s`.
            I cannot find a reference explaining the bandwidth limitation
            of a single thread to the main memory
            (given that there is enough bandwidth to the L3 cache,
            maybe related to that the L3 cache is multiple slices connected via a ring bus)
            but this does seem to be the range what other people can achieve as well
            on similar chips. At least this is higher than 1/8 the maximum memory
            bandwidth of `45.8 GiB/s` from all the cores.

            Another interesting observation is that the cache reference count is about
            one per `32` bytes. This does not change too much when switching to the
            SSE2 kernel even though the store instruction isn't one per `32` bytes anymore.
            I suspect this is related to the fact that the bus between the `L2` and `L3`
            cache is `32` bytes.

        2. Non-temporal stores

            When using non-temporal stores, the cache reference and miss are almost zero
            for all buffer sizes (there is a very small amount of cache references
            for the `64 MiB` buffer, less than `0.1 %` that of the normal stores).
            The performance also remains almost constant across all the sizes.
            GCC generates an address computation with one fewer instruction for this version
            (hense why I said the normal store version may not be the most efficient).
            The cost per element is `2.25` instructions (`2` extra instructions per iteration)
            `0.230` to `0.231` ns and `0.823` to `0.826` cycles.
            (The `4 KiB` buffer has a higher time and instruction/cycle count
            due to the outter loop.) This suggests that
            when the data can fit in the `L1d` or `L2` cache, the non-temporal stores
            can decrease the performance.
            OTOH, if the data is in `L3` cache or the main memory, the non-temporal store
            will have equal or better performance.
            The bandwidth to main memory we achieved in this case is `17.3 GiB/s`.


    2. Intel Core i7-6700K

        L1d: 128 KiB

        L2: 1 MiB

        L3: 8 MiB

        1. Normal stores

            As a "client" \*Lake cpu with AVX2 and no AVX512,
            this behaves very similar to the i9-10885H.
            For some reason, though, the outter loop doesn't seem to have too much effect
            and the increased in the instruction is completely taken care of by increase in IPC.
            The maximum performance achieved for normal store is `0.201` ns, `2.375` instructions
            and `0.824` cycles per element with the time and cycles increased to
            `0.216` ns, `0.884` cycles and `0.308` ns, `1.260` cycles
            for the `4 MiB` and the `64 MiB` buffer sizes respectively.
            The added cost for cache miss appears to be `3.48` cycles per iteration
            for the `64 MiB` buffer.

            The cache reference rate is also very similar to i9-10885H at
            `0.130`, `0.138` and `0.147` per element
            for `0.5 MiB`, `4 MiB` and `64 MiB` buffer size
            and a cache miss of `0.0947` (`64.4 %`) for the `64 MiB` buffer.
            Maximum main memory bandwidth achieved is `13.0 GiB/s`.

        2. Non-temporal stores

            The non-temporal version is also very similar to i9-10885H.
            The store causes about `0.039` cycles or `0.010` ns compared to the fastest
            normal store version but the cost is relatively constant for different buffer sizes.
            The costs for the `0.5 MiB` and `64 MiB` sizes are
            `0.211` ns, `0.864` cycles and `0.215` ns, `0.877` cycles respectively.
            The main memory bandwidth achieved is `18.6 GiB/s` (`64 MiB` buffer).

    3. Intel Core i9-7900X

        L1d: 32 KiB

        L2: 1 MiB

        L3: 13.75 MiB

        Despite being a desktop processor (Core series),
        the michroarchitecture is actually "Skylake (server)".
        This means that in additional to the availability of AVX512,
        the memory system is also different from the "\*Lake (client)" microarch
        in the other two CPUs.

        1. Normal stores

            Other than a slight increase in the instruction count the `4 KiB` and `0.5 MiB`
            buffer size have exactly the same performance of
            `0.107` ns and `0.429` cycles per element.
            Contrary to and as stated in the perf document,
            the cache reference and miss rate is basically zero
            when the data can fit in the `L2` cache.
            As we move to the `L3` cache with the `4 MiB` buffer,
            the cache refs rate becomes `0.0625` per element with no misses
            and the cost per element becomes `0.148` ns and `0.592` cycles.
            For main memory with the `64 MiB` buffer, the cache refs and miss rate are
            `0.0619` and `0.0495` (`80 %`) per element and the performance drops to
            `0.278` ns and `1.11` cycles per element, a cost of `10.9` cycles
            per loop iteration.
            The main memory bandwidth achieved is `14.4 GiB/s`.

            Note that the cache reference rates corresponds to about `64` bytes per reference.
            This agrees with the `64` bytes wide interface between the `L2` and `L3` cache
            on the Skylake (server) microarch.

        2. Non-temporal stores

            The cost stays very flat at `0.174` - `0.178` ns and `0.685` - `0.697` cycles
            per element. This is significantly slower than the performance
            when we hit the L3 cache but is also significantly faster than
            when the normal stores hits the main memory.
            Bandwidth achieved is about `22.5 GiB/s`.

    In general, I'm a little bit surprised that the cache miss rate is so high
    for such a predictable memory access pattern.
    I'll assume it's caused by reaching a limit of single thread memory bandwidth
    so that the prefetcher simply cannot keep up.
    We've confirmed that staying in L2 adds very little cost even when we are only computing
    a single sine wave. We also checked the overhead of the non-temporal write.
    With enough computation on the thread these limitations shouldn't be major problems.
    In terms of the memory bandwidth, it'll be more interesting
    when there are multiple threads running simultaneously.
    This is what we'll test [next](Ring-Buffer-Between-Two-Threads).

    Note that some of the measurements here, especially the ones about cache reference count,
    may be affected by the prefetcher.
    Turning off the prefetcher produces a lower cache reference rate in some of the measurements.
