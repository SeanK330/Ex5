# Ex5
https://github.com/SeanK330/Ex5.git

## Answer for Question 3:
Since foo object is allocated on the heap, it is shared across threads. So both threads access the same foo object, and increment the value of bar simutaneously. 
since ++ is not an atomic operation, when two threads run ++ on the same memory address, they can override the other thread's result.
For example, the result of the ++ operation of thread1 is x and it is written to a register. Before thread1 writes x to memory, there is a context switch to thread2, and lets assume thread2 increments the value of bar by 100 before another context switch to thread1, so thread1 continues from the exact place it stopped, so it loads the value x to bar. so now bar is x instead of x+100. 

**So the output of the program is any integer between 10000 and 20000.**
