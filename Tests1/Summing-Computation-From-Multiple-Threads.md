From the previous tests, we've seen how the memory system behavies with multiple threads
and also for passing computation results between two threads.
Neither of these seems to put any significant limit on the performance.
Now, the next step is to put everything together and see if the performance still holds up.
We'll simutaniously do the computation on all the threads and also connect all of them together
to produce a single output by summing the results from all the workers.
This is very closed to what we'll use in the real world except that
we are not accumulating the phase or computing any ramps.

Compared to the previous tests, instead of/in additional to focusing on only the throughput,
we'll pay more attention to the timing of the output this time.
Using a nominal output sampling rate of `625 MS/s`,
we'll calculate a minimum throughput by measureing the longest time it takes
to output a certain number of samples/length of output.
Additionally, we'll also calculate the minimum delay required
in order to achieve a certain output throughput.

The results of the tests are lists of cycle counts
(returned from `rdtsc` instruction on x86) one for each output blocks
(`16384` samples per block).
It is encoded as described [here](Time-Encoding-For-Combined-Multithreaded-Tests)
and the results are also compressed using `zstd -19`.

1. Intel Core i9-10885H

    CPU frequency governor: performance

    For the raw data, see the data files under [this directory](https://github.com/nacs-lab/datastream-test/tree/21bb89e4829731c8f4d8415729ec41a86cebf911/data/multi-threads-compute/i9-10885h).

    ![Minimum Speed](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i9-10885h_minspeed.png)

    ![Required Delay](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i9-10885h_delay.png)

2. Intel Core i7-6700K

    CPU frequency governor: performance

    For the raw data, see the data files under [this directory](https://github.com/nacs-lab/datastream-test/tree/21bb89e4829731c8f4d8415729ec41a86cebf911/data/multi-threads-compute/i7-6700k).

    ![Minimum Speed](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i7-6700k_minspeed.png)

    ![Required Delay](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i7-6700k_delay.png)

3. Intel Core i9-7900X

    CPU frequency governor: performance

    We did two test runs on this machine.
    The first one is very similar to the ones on the other two machines
    and the second one is longer with more trails
    and with a new set using `32 KiB` of local buffer.

    For the raw data, see the data files under [these two](https://github.com/nacs-lab/datastream-test/tree/21bb89e4829731c8f4d8415729ec41a86cebf911/data/multi-threads-compute/i9-7900x)
    [directories](https://github.com/nacs-lab/datastream-test/tree/21bb89e4829731c8f4d8415729ec41a86cebf911/data/multi-threads-compute/i9-7900x-2).

    ![Minimum Speed 1](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i9-7900x_minspeed.png)

    ![Required Delay 1](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i9-7900x_delay.png)

    ![Minimum Speed 2](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i9-7900x-2_minspeed.png)

    ![Required Delay 2](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/imgs/multi-threads-compute-i9-7900x-2_delay.png)
