1. Event callback overhead

    We noticed some possible overhead when we enabled event callbacks on each of the work.
    Since we may actually want to use the event callback, let's see if the overhead is real
    and if it is managable.

    In the previous test we enabled three event callbacks for every event but in the real code
    the most important one is the `CL_COMPLETE` event which tells us when we can push the data
    to the AWG driver. So let's measure the overhead with all (8) combinations
    of event callbacks enabled. The event callback types will be marked with a three-tuple
    in which the enable state of the callbacks are shown as `0` or `1` in the order of
    `CL_SUBMITTED`, `CL_RUNNING` and `CL_COMPLETE` events.

    The full code for the test can be found in [`opencl-event-overhead.cpp`](https://github.com/nacs-lab/datastream-test/blob/1da67f0e97ec80c1b12a9952475c12309e8513c4/test/opencl/opencl-event-overhead.cpp) and the results can be found under [`data/cl-event-overhead`](https://github.com/nacs-lab/datastream-test/tree/1da67f0e97ec80c1b12a9952475c12309e8513c4/data/cl-event-overhead).

    The test results are plotted below.
    Each lines corresponds to a different set of event callbacks enabled
    and are labeled using the three-tuple as mentioned above,
    The time per run is measured from the total time of 1024 repititions
    and each data point is measured about 150 to 200 times.
    The dots shows each individual measurement and the line shows the average.

    1. Intel UHD 530

        ![Timing](https://github.com/nacs-lab/datastream-test/blob/1da67f0e97ec80c1b12a9952475c12309e8513c4/imgs/cl-event-overhead_intel-gpu-1912.png)

    2. Intel UHD 640

        ![Timing](https://github.com/nacs-lab/datastream-test/blob/1da67f0e97ec80c1b12a9952475c12309e8513c4/imgs/cl-event-overhead_intel-gpu-9bc4.png)

    3. AMD Radeon RX 5500 XT

        ![Timing](https://github.com/nacs-lab/datastream-test/blob/1da67f0e97ec80c1b12a9952475c12309e8513c4/imgs/cl-event-overhead_amd-gpu-gfx1012.png)

    Huh, so there is a pretty big overhead on both GPUs and the overhead also seems to
    increase the uncertainty of the timing as well.
    Relatively speaking, the overhead on the AMD GPU is much larger
    (3x for small sizes and remains significant until a buffer size of about `2` to `4 MiB`)
    Howver, the absolute overhead is larger for the Intel GPU at small sizes
    though the overhead on the Intel UHD 640 seems to become negative
    starting from `512 KiB` buffer...
    This overhead is a little too much for us
    although it could be slightly better in the real code,
    where we'll only be waiting for the final events rather than all the intermediate ones
    and the time per kernel is also higher (both because we are doing more computation
    and that the final transfer to the main memory has a much lower bandwidth).
    We should do more tests that are more closely mapped to the real workload
    including fewer event callbacks and doing it only on the result of `clEnqueueMapBuffer`.
    We'll also try to see if waiting on the event in another thread makes any difference...
