From the previous tests, we've seen how the memory system behaves with multiple threads
and also for passing computation results between two threads.
Neither of these seems to put any significant limit on the performance.
Now, the next step is to put everything together and see if the performance still holds up.
We'll simultaneously do the computation on all the threads and also connect all of them together
to produce a single output by summing the results from all the workers.
This is very closed to what we'll use in the real world except that
we are not accumulating the phase or computing any ramps.

The results of the tests are lists of cycle counts
(returned from `rdtsc` instruction on x86) one for each output block
(`16384` samples per block).
It is encoded as described [here](Time-Encoding-For-Combined-Multithreaded-Tests)
and the results are also compressed using `zstd -19`.

Compared to the previous tests, instead of/in addition to focusing on only the throughput,
we'll pay more attention to the timing of the output this time.
For all of the tests below, the first plot shows the minimum speed
to output a given number of samples based on the longest time it takes to do so.
The sample count is converted to a time using a nominal output sampling rate of `625 MS/s`.
The second plot shows what the minimum delay in the output
(i.e. how far behind we should allow the physical output to be
compared to the sample we are calculating) we need in order to sustain a given throughput.
The delay is converted from sample count using the same `625 MS/s` sampling rate.
We calculate this by making sure that the physical output will never catch up to
the computation when it is started behind the computation by the set amount
at any point during the recording.
The two plots show very similar information but the second plot is slightly more relaxed.
This is because even if the average speed over a number of samples can dip below a certain value,
as long as these are isolated enough, the delay between the computation and the output
can allow the output to continue without interruption.

1. Intel Core i9-10885H

    CPU frequency governor: performance

    For the raw data, see the data files under [this directory](https://github.com/nacs-lab/datastream-test/tree/24b83f86af2d52f4e218f50b3d224a1744e32104/data/multi-threads-compute/i9-10885h).

    Minimum speed:

    ![Minimum Speed](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i9-10885h_minspeed.png)

    Required delay:

    ![Required Delay](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i9-10885h_delay.png)

2. Intel Core i7-6700K

    CPU frequency governor: performance

    For the raw data, see the data files under [this directory](https://github.com/nacs-lab/datastream-test/tree/24b83f86af2d52f4e218f50b3d224a1744e32104/data/multi-threads-compute/i7-6700k).

    Minimum speed:

    ![Minimum Speed](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i7-6700k_minspeed.png)

    Required delay:

    ![Required Delay](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i7-6700k_delay.png)

3. Intel Core i9-7900X

    CPU frequency governor: performance

    We did two test runs on this machine.
    The first one is very similar to the ones on the other two machines
    and the second one is longer with more trails
    and with a new set using `32 KiB` of local buffer.

    For the raw data, see the data files under [these two](https://github.com/nacs-lab/datastream-test/tree/24b83f86af2d52f4e218f50b3d224a1744e32104/data/multi-threads-compute/i9-7900x)
    [directories](https://github.com/nacs-lab/datastream-test/tree/24b83f86af2d52f4e218f50b3d224a1744e32104/data/multi-threads-compute/i9-7900x-2).

    Minimum speed for the first test:

    ![Minimum Speed 1](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i9-7900x_minspeed.png)

    Required delay for the first test:

    ![Required Delay 1](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i9-7900x_delay.png)

    Minimum speed for the second test:

    ![Minimum Speed 2](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i9-7900x-2_minspeed.png)

    Required delay for the second test:

    ![Required Delay 2](https://github.com/nacs-lab/datastream-test/blob/24b83f86af2d52f4e218f50b3d224a1744e32104/imgs/multi-threads-compute-i9-7900x-2_delay.png)

The effect of the local buffer is what I'd like to see from this
but unfortunately it is a bit unclear.
It seems that some runs have a pathological delay of hundreds of ms
which I really doubt if it is related to the local buffer.
If this actually happens in the real experiment,
I don't really think it'll be caused by something we can control on the algorithm side
so the best thing we can do is probably to fail gracefully and let the main control computer
know about it so that we can try again/continue and discard the data.
In any case, it seems that we can generate 100 traps on the AWG computer
using no more than `10 ms` of delay and with no local buffers.
