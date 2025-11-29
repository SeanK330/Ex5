# Ex5
https://github.com/SeanK330/Ex5.git

## Answer for Question 3:
Since foo object is allocated on the heap, it is shared across threads. So both threads access the same foo object, and increment the value of bar simutaneously. 
since ++ is not an atomic operation, when two threads run ++ on the same memory address, they can override the other thread's result.
For example, the result of the ++ operation of thread1 is x and it is written to a register. Before thread1 writes x to memory, there is a context switch to thread2, and lets assume thread2 increments the value of bar by 100 before another context switch to thread1, so thread1 continues from the exact place it stopped, so it loads the value x to bar. so now bar is x instead of x+100. 

**So the output of the program is any integer between 10000 and 20000.**

## Answer for Question 4:
synchronized means only one thread at a time can run the method. Java uses lock before the function's body is ran, and unlocks the mutex after the function returns.
## Answer for Question 5:
It does the same as previously, but is used to protect a critical section instead of a function. "this" is the object key. A thread needs to have the object key in order to enter the section
## Answer for Question 6:
This does the same as code in question 3, but now we have 10 threads and loop runs for 10 miliion iterations.
The output is the value of bar which is different every time we run the process, and the time it took for the process to run, which is about 40 ms
## Answer for Question 7:
This uses the synchronized keyword to protect the incrementing function. This time we get the correct value every time (100,000,000) but the process runs for 12 seconds.
