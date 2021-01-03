The time points increases monotonically by a small amount for each point
so it is more efficient to record only the time differences between each point.
To further reduce the number and to take advantage of the fact that the time differences
should be very similar to each other, we also record the minimum time differences
and subtract it out from all the time differences.

The final array is therefore,

    [t_0][dt_min][dt_1 - dt_min][dt_2 - dt_min]...

where `dt_i = t_i - t_{i-1}` and `dt_min = min(dt_i)`.

Each number is then encoded using a variable length encoding similar to [`LEB128`](https://en.wikipedia.org/wiki/LEB128)
except that the first size break is `15` bits instead of `7` to make it better suited
for the range of integers we have.

The encoding program can be found at [`diff-uint64.cpp`](https://github.com/nacs-lab/datastream-test/blob/21bb89e4829731c8f4d8415729ec41a86cebf911/test/diff-uint64.cpp)
