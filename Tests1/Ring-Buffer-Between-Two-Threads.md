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
