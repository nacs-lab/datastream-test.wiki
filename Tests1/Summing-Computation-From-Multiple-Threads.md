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
