How do we sort numbers that won't fit in main memory?
Let's do it with example.
Assume we have 32 GB of numbers and have machines available with 8 GB RAM only.
The first step is to divide data into 4 parts so that (8*4 = 32) can be sorted individually.
Now we have 4 (variable k) machines with 8 GB (variable n) of data sorted, we need to merge them.

We can't just merge them since again merged data won't fit in memory.

Method 1:
Pick a minimum from all 4 machines and output the minimum out of these into a file.
Then pick the next minimum from the machine from which you got the minimum and then again ouput the minimum of these 4 numbers to the file.

Complexity: (Find min. from 4 machines) * (Repeat for 4 * 8 GB nos) = (k) * (nk)
No of reads: nk (Since each numbers is read from each machine one by one)
No of writes: nk (Since one by one each number is written to the file).

Method 2:
1. The step where we have to find minimum that takes O(k) could be improved to O(logk) by using min heaps.
Create a min heap by taking the minimum from 4 machines.
2. Ouput the minimum to file which is at the top of min heap. Remove minimum from heap and add the next number from the array from which this minimum was taken into the heap. (Note: we need to store from which array each element was taken into the heap so that we know what array the element to take next.)
3. Repeat Step 2 until all arrays are empty.

Complexity: (Create min heap of 4 elements) + (Removal and heapify + Addition and heapify) * (Repeat steps for nk elements) = k + (logk + logk) * nk = logk * nk
No of reads: nk
No of writes nk

Method 3:
nk reads and nk writes are a lot. Instead of reading single numbers one by one and performing nk I/O operations, we can read a batch of elements and output a batch. 
1. If we have 4 nodes with 8 GB data each, we can use max buffer size of (8GB) / (4 reads + 1 write) = 8/5 GB.
2. So load 4 buffers with 8/5 data each. Create min heap and output to buffer like the step above. But write to file only when the output buffer of size 8/5 GB is full. 


Other things to consider:
What if one of the machines fails. How do we recover lost data.
One way is to store the mapping of what machine had what range of numbers. So if a machine fails, reload the new machine with same range of numbers and sort them.



