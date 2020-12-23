For generating the output, the data flow is uni-directional and converging,
i.e. we are always passing data from one computation to the next without any feedback
and each computation only have at most one consumer.
Because of this, we only need thread synchronizations between two threads at a time
and only need to pass data from one to the next.

In this page, we'll test what is the best strategy to do this.
In general, we want to make sure the workers are always doing useful work
(or if there is an imbalance in the workload the one with more workload should never be idling).
This means that,

1. The threads are not spending time waiting for one another.

    There should be enough buffer between each workers
    so that time jitter in one worker does not directly affect another.

2. The threads are not fighting with each other.

    We need to minimize the bus traffic and flip-flop caused by the synchronization.
    These could cause one thread to spend a lot of time trying to do synchronization
    even though both sides are actually ready to go.

More concretely, here is a list of issues/options to investigate.

1. Whether a worker is memory bound or computational bound.

    Note that here, "computation" includes all the works that is not used for synchrnoizing
    with the other thread. It might include real computation, I/O, or synchrnoization
    with a third thread.
    What matters is whether the thread is saturating the bandwidth of a memory channel.

    Based on what we measured with a single thread,
    I would assume that we are most likely not going to be memory bound unless the buffer
    is in the main memory.
    OTOH, this might change if a thread is consuming the output from more than one threads.

2. The balance of the workload on the producer and consumer side.

    Of course we want the workload to be as balanced as possible but it'll never be perfect.
    It'll be interesting to see how the workload balance affects the performance.
    Due to the symmetry of the ring buffer, I would expect the case where the producer
    or the consumer being faster to be very similar to each other.

3. Buffer size

    A larger buffer means less probability of conflict.
    OTOH, we would most likely still want the buffer to be in the `L3` cache
    to maximize the memory bandwidth.
    (Do note that if we are compute bound overall
    we might get away with always hitting the main memory.
    This might be the case since even with `1.25 GS/s` sampling rate
    we only need `5 GB/s` of `float32` which is within the bandwidth limit.)

3. Frequency and granularity of buffer synchrnoization

    For a ring buffer, each side owns a section of the buffer
    and will pass it to the side when it finishes working on it
    (whether it being read or write).
    Two related questions are how often this synchronization should be done
    and the basic unit of data to be passed at one time.

    More frequent synchronization allow minimizing the wait time on the other thread
    but also cause more slowdown on the current thread.
    Similarly, a finer granularity allows more flexible synchronization strategy
    and also more frequent synchronization.
    OTOH, with a very course granularity, say if the whole buffer is split into
    a few different blocks which are synchrnoized one at a time,
    we could simplify the synchrnoization logic and potentially even using different
    flags in the memory to control the ownership of the blocks to reduce contention.

4. Back-off strategy

    As in a spin lock, when one thread failed to acquire a new section of memory
    in the ring buffer, it needs to back off from checking again
    to reduce bus contention and to allow the other thread to release the buffer.
    We may need to implement an exponential back-off strategy using `pause` on x86.
    This may not be necessary on ARM when using `wfe` and `sev` pair.

5. Cache hint / manipulation

    Before handing off memory from one thread to another,
    we in principle want to make sure that it is not in a modified state in our private cache.
    This is ideally done with a ["push for sharing" instruction](https://sites.utexas.edu/jdm4372/2019/02/18/intels-future-cldemote-instruction/)
    which will be coming to the next generation of server CPU's from Intel
    but is unfortunately not available at the moment.
    The next best option may be the `clwb` instruction which should be available on
    Skylake-X (i.e. "Skylake (server)") as well as Zen2.
    However, it is a mandatory control instead of a hint
    so it may actually have a negative impact on the performance.
    On ARM, `dc cvac` (AArch64) or `dccmvac` (AArch32) should have a similar function
    to `clwb` on x86.

Note that we'll only test two threads here so the communication channel between them can
use the full memory bandwidth available to a core.
This will likely change when more threads are added.

1. Store memory bandwidth

    Even though we are measuring the communication between the two threads
    we'll start by measuring the write memory bandwidth from a single thread.
    This is similar to the test we did previously
    but will have minimum computation overhead on the threads
    so it'll hopefully be memory bound.

    The test is in [`cpu-write-bandwidth.cpp`](https://github.com/nacs-lab/datastream-test/blob/3886b7b71f7e3c682a5a7847f62fc509e68167c6/test/cpu/cpu-write-bandwidth.cpp).

    1. Intel Core i9-10885H

        When running under powersave frequency governer.

        |Cache Level|Buffer Size|Bytes/ns|Bytes/cycle|
        |-----------|-----------|--------|-----------|
        |        L1d|      4 KiB|    95.5|       27.1|
        |         L2|    0.5 MiB|    35.5|        9.9|
        |         L3|      4 MiB|    33.6|        9.4|
        |Main Memory|     64 MiB|    15.9|        4.5|

        When running under performance frequency governer,
        which on my laptop set the frequency of the CPU to max.

        |Cache Level|Buffer Size|Bytes/ns|Bytes/cycle|
        |-----------|-----------|--------|-----------|
        |        L1d|      4 KiB|   128.7|       27.0|
        |         L2|    0.5 MiB|    49.6|       10.3|
        |         L3|      4 MiB|    47.1|        9.8|
        |Main Memory|     64 MiB|    16.4|        3.4|

        So it seems that the bandwidth to the cache is proportional to the clock
        since the bytes per cycle is pretty much constant when we change the frequency.
        On the other hand, the bandwidth to the main memory is more or less constant
        and the bytes per cycle drops when the frequency is increased
        so it is probably limited by the external/memory clock that isn't scaled
        with the CPU clock.

    2. Intel Core i7-6700K

        |Cache Level|Buffer Size|Bytes/ns|Bytes/cycle|
        |-----------|-----------|--------|-----------|
        |        L1d|      4 KiB|   123.4|       26.9|
        |         L2|    0.5 MiB|    49.3|       10.7|
        |         L3|      4 MiB|    42.7|        9.3|
        |Main Memory|     64 MiB|    12.9|        2.8|

    3. Intel Core i9-7900X

        |Cache Level|Buffer Size|Bytes/ns|Bytes/cycle|
        |-----------|-----------|--------|-----------|
        |        L1d|      4 KiB|   246.1|       61.9|
        |         L2|    0.5 MiB|    79.6|       19.9|
        |         L3|      4 MiB|    27.0|        6.8|
        |Main Memory|     64 MiB|    13.1|        3.3|

        It seems that somehow there's a much bigger difference between the `L1d` bandwidth
        and the `L3` bandwidth on this chip which seems to occur mostly between `L2` and `L3`.
        Something about the core count and interconnect maybe?


    The write bandwidth to `L1d` is fairly closed to the bus width between the CPU and the cache
    which is `32` bytes for the client core and `64` bytes for the server core.
    The bandwidth to the main memory also agrees with what we measured when the CPU is doing
    additional computation (but still memory bound).

    Next, instead of measuring the ring buffer (what this page was supposed to be about),
    I actually want to see first what effect memory access from other cores has.
    For that, we'll basically repeat the same benchmark here,
    but with a different number of other cores also running the same test.

2. Store memory bandwidth with other threads

    We use thread affinity to pin each thread to a core. We also use the same buffer size
    on each threads and makes sure that the other threads are running throughout
    the test.

    1. Intel Core i9-10885H

        When the buffer fits in the `L1d` cache, the result is roughly what we expected.
        For a `8 KiB` buffer for each thread,
        each element take `0.0381` ns or `0.137` cycles when the total thread count is
        no more than 8 (i.e. core count). When hyperthreading/SMT is used,
        the cost for each element becomes `0.0729` ns and `0.262` cycles
        which is actually slightly better than twice the value for a single thread on each core.
        When all 16 logical cores are used there is a slight decrease in frequency
        from about `3.58` GHz to `3.36` GHz.

        When the buffer fits in `L2` cache but not `L1d`
        (and the combined size also fits in `L3`),
        there appears to be a decrease in performance
        as more threads are writing to the memory.
