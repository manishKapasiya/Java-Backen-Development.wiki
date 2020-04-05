## Q1) Why start() method is not final?
Ans) I did not find a good reason for that. The only thing we can think of is when the developers developed this class they might have thaught that there 
can be other scenarios where this method can be overrriden. That's why this is declared as not final.

## Q2) Context scope ?
Ans) A normal variable will be read and write to the thread local storage, where as static variables will be common to all those threads which have same context ,
otherwise use volatile to share common variables among different threads running on different context.

![Thread Context](https://photos.app.goo.gl/YKvReS3QKFT1m2Cj6)

## Q3) Context Switching?
Ans) A context switch is the process of storing the state of a process or thread, so that it can be restored and resume execution at a later point.
There are three potential triggers for a context switch:

•	Multitasking, Interrupt handling, User and Kernel mode switch.

## Q4) Round-robin scheduling algorithm? Other scheduling algorithms?
Ans) Round Robin is a CPU scheduling algorithm where each process is assigned  a fixed time slot in a cyclic way.

Advantages	Disadvantages
Fairness : Equal time (quantum)	Larger waiting time
FIFO	Low throughput
	Gant chart too big for smaller processes
	Time consuming for smaller processes
![Round_Robin](https://photos.app.goo.gl/aigQX6c1s1FBnf3d7)

## Q5) Which scheduling algorithm does JVM uses?
## Q6) Race condition in Multi-threading?
## Q7) Multi-tasking vs Parallelism?
## Q8) Critical section
## Q9) Volatile?
