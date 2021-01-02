From the previous tests, we've seen how the memory system behavies with multiple threads
and also for passing computation results between two threads.
Neither of these seems to put any significant limit on the performance.
Now, the next step is to put everything together and see if the performance still holds up.
We'll simutaniously do the computation on all the threads and also connect all of them together
to produce a single output by summing the results from all the workers.
This is very closed to what we'll use in the real world except that
we are not accumulating the phase or computing any ramps.
