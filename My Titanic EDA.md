deadlock: system model-deadlock characterization-methods for handling deadlock-deadlock prevention-avoidance-detection-recovery from deadlock explain each topic as 10 mark(operating system)

Operating System – Deadlock (10-Mark Answers)

These are exam-ready answers for each topic, written in simple English with definitions, detailed explanations, examples, diagrams, and conclusions. You can study each topic separately for a 10-mark question.



1\. Deadlock – System Model (10 Marks)

Definition

A deadlock is a situation in an operating system in which two or more processes wait indefinitely for resources held by one another. As a result, none of the processes can continue execution.



Example: Process P1 holds a printer and waits for a scanner, while Process P2 holds the scanner and waits for the printer. Both processes wait forever.



1\. System Model

A computer system consists of a finite number of resources that are shared among several processes.



Resources may include:



CPU



Main memory



Printers



Files



I/O devices



Database locks



Each resource type may have one or more instances.



2\. Resource usage sequence

A process uses a resource in the following order:



Request: The process requests a resource.



Use: The operating system allocates the resource, and the process uses it.



Release: After completing its work, the process releases the resource.



If the requested resource is unavailable, the process must wait until it becomes available.



3\. Example of deadlock

Consider two processes, P1 and P2, and two resources, R1 and R2.



P1 holds R1 and requests R2.



P2 holds R2 and requests R1.



P1 waits for P2 to release R2.



P2 waits for P1 to release R1.



Neither process can proceed. This situation is called deadlock.



Deadlock example



Process P1



Holds R1



Waits for R2



Process P2



Holds R2



Waits for R1



Both processes wait indefinitely.



4\. Resource Allocation Graph (RAG)

A Resource Allocation Graph represents the relationship between processes and resources.



Circle: Represents a process.



Rectangle: Represents a resource.



Request edge (P → R): A process requests a resource.



Assignment edge (R → P): A resource is allocated to a process.



A cycle in the graph indicates a possible deadlock. If every resource type has only one instance, a cycle indicates deadlock.



5\. Effects of deadlock

Processes remain blocked.



Resources cannot be used efficiently.



System performance decreases.



Other processes may experience delays.



The system may require manual intervention or process termination.



Conclusion

The system model explains how processes request, use, and release resources. Deadlock occurs when processes wait indefinitely for resources held by other processes.



2\. Deadlock Characterization (10 Marks)

Definition

Deadlock characterization is the study of the necessary conditions under which deadlock occurs and how deadlocks can be represented using resource allocation graphs.



1\. Four necessary conditions for deadlock

Deadlock can occur only when all four of the following conditions hold simultaneously.



a) Mutual Exclusion

At least one resource must be non-shareable. Only one process can use that resource at a time.



Example: A printer can serve only one printing job at a time.



b) Hold and Wait

A process holds one or more resources while waiting for additional resources held by other processes.



Example: P1 holds a printer and waits for a scanner.



c) No Preemption

Resources cannot be forcibly taken away from a process. The process must release the resources voluntarily after completing its task.



Example: A process holding a printer cannot normally be forced to release it before its printing operation finishes.



d) Circular Wait

A circular chain of processes exists in which each process waits for a resource held by the next process.



Example:



P1 waits for a resource held by P2.



P2 waits for a resource held by P3.



P3 waits for a resource held by P1.



This forms a circular chain.





Circular wait: P1 → P2 → P3 → P1



2\. Resource Allocation Graph

A Resource Allocation Graph (RAG) is used to represent resource requests and allocations.



It contains:



Process nodes, represented by circles.



Resource nodes, represented by rectangles.



Request edges from processes to resources.



Assignment edges from resources to processes.



3\. Role of cycles in deadlock

The presence of a cycle has the following meaning:



Single instance of each resource type: A cycle indicates deadlock.



Multiple instances of a resource type: A cycle indicates the possibility of deadlock, but does not always mean deadlock exists.



4\. Importance of deadlock characterization

Helps identify deadlock conditions.



Helps design deadlock prevention techniques.



Helps analyze resource allocation.



Supports deadlock detection and recovery.



Helps improve operating system reliability.



Conclusion

Deadlock characterization is based on four necessary conditions: mutual exclusion, hold and wait, no preemption, and circular wait. Understanding these conditions helps the operating system prevent or manage deadlocks.



3\. Methods for Handling Deadlock (10 Marks)

Definition

Deadlock handling refers to the techniques used by an operating system to prevent, avoid, detect, or recover from deadlock situations.



There are four major methods of handling deadlock.



1\. Deadlock Prevention

The operating system ensures that at least one of the four necessary conditions for deadlock never occurs.



Example: Require a process to request all its resources before execution begins.



Advantage: Deadlock is prevented.



Disadvantage: Resource utilization may be poor, and processes may wait unnecessarily.



2\. Deadlock Avoidance

The operating system examines each resource request before granting it. A request is granted only if the system remains in a safe state.



Common algorithms include:



Banker’s Algorithm



Resource Allocation Graph algorithm (for suitable single-instance cases)



Advantage: Avoids entering an unsafe state.



Disadvantage: Requires information about maximum resource needs in advance.



3\. Deadlock Detection

The operating system allows resource allocation to proceed and periodically checks whether deadlock has occurred.



Common techniques include:



Wait-for graph for single-instance resource types.



Detection algorithms based on allocation, request, and available-resource data for multiple instances.



Advantage: Resources can be allocated more freely.



Disadvantage: Deadlock may remain until it is detected.



4\. Recovery from Deadlock

After detecting deadlock, the operating system takes action to break it.



Recovery methods include:



Terminating one or more processes.



Preempting resources.



Rolling back a process to a safe checkpoint.



Advantage: Allows the system to resume normal operation.



Disadvantage: May cause loss of work or require restarting processes.



Comparison of deadlock handling methods

Method



Main idea



Major limitation



Prevention



Break a necessary condition



Restricts resource usage



Avoidance



Grant requests only if safe



Requires advance information



Detection



Find deadlocks after they occur



Deadlock can affect performance



Recovery



Break an existing deadlock



May lose completed work



5\. Ignore the deadlock problem

Some operating systems may ignore deadlocks if they are considered sufficiently rare and the cost of handling them is high. This approach is sometimes called the Ostrich Algorithm.



However, it is not suitable for every system, especially safety-critical systems.



Conclusion

The four main methods are prevention, avoidance, detection, and recovery. The operating system chooses an approach according to system requirements, performance, and resource availability.



4\. Deadlock Prevention (10 Marks)

Definition

Deadlock prevention is a technique in which the operating system ensures that at least one of the four necessary conditions for deadlock is permanently eliminated.



Techniques for deadlock prevention

1\. Eliminate Mutual Exclusion

Make resources shareable wherever possible.



Example: Read-only files can be shared by multiple processes.



Limitation: Some resources, such as printers and certain devices, cannot be shared safely.



2\. Eliminate Hold and Wait

Require a process to request all the resources it needs before it starts execution.



Alternatively, a process holding resources must release them before requesting additional resources.



Example: A process must obtain both a printer and a scanner before beginning its task.



Advantages:



Prevents the hold-and-wait condition.



Makes resource allocation easier to manage.



Disadvantages:



Resources may remain unused for long periods.



A process may not know all its resource needs in advance.



Starvation may occur.



3\. Eliminate No Preemption

Allow the operating system to take resources away from a process under suitable conditions.



If a process requests a resource that is unavailable, it may have to release the resources it already holds and try again later.



Example: The system can reclaim certain preemptible resources, such as CPU time.



Limitation: Some resources, such as a printer during an ongoing operation, cannot be safely preempted.



4\. Eliminate Circular Wait

Assign a unique ordering to all resource types. Processes must request resources only in increasing order.



Example: Suppose resources have the order:



R

1

<

R

2

<

R

3

R

1

​

&#x20;<R

2

​

&#x20;<R

3

​

&#x20;

A process holding

R

1

R

1

​

&#x20; may request

R

2

R

2

​

&#x20;, but a process holding

R

3

R

3

​

&#x20; cannot request

R

1

R

1

​

&#x20;.



This prevents a circular chain of resource requests.



Advantages of deadlock prevention

Deadlock cannot occur if the prevention rules are correctly enforced.



The system does not need to detect deadlock afterward.



Resource allocation becomes more predictable.



Disadvantages of deadlock prevention

Resource utilization may decrease.



Processes may experience longer waiting times.



Concurrency may be reduced.



Some resource requests become unnecessarily restricted.



Conclusion

Deadlock prevention eliminates at least one necessary condition for deadlock. It is effective, but strict restrictions may reduce resource utilization and system performance.



5\. Deadlock Avoidance (10 Marks)

Definition

Deadlock avoidance is a technique in which the operating system carefully allocates resources so that the system never enters an unsafe state.



Unlike prevention, avoidance does not permanently eliminate a necessary condition. Instead, it examines each request before granting it.



1\. Safe state

A system is in a safe state if there exists a safe sequence in which every process can obtain its remaining required resources, complete execution, and release its resources.



A safe sequence is an order of processes that allows all processes to finish.



2\. Unsafe state

An unsafe state is a state in which the operating system cannot guarantee that all processes will finish successfully under the current allocation.



Important: An unsafe state does not necessarily mean that deadlock has already occurred. It means deadlock is possible.



3\. Safe state example

Suppose there are 10 instances of a resource.



Process



Allocated



Maximum need



Remaining need



P1



3



7



4



P2



2



4



2



P3



2



6



4



Total allocated resources:



3

\+

2

\+

2

=

7

3+2+2=7

Available resources:



10

−

7

=

3

10−7=3

Now examine the remaining needs:



P2 needs 2 resources, and 3 are available. P2 can finish and release its 2 allocated resources. Available resources become 5.



P1 needs 4 resources, and 5 are available. P1 can finish and release its 3 resources. Available resources become 8.



P3 needs 4 resources, and 8 are available. P3 can finish.



Therefore, a safe sequence is:



P

2

→

P

1

→

P

3

P2→P1→P3

​

&#x20;

The system is in a safe state.



Banker's Algorithm is a deadlock avoidance algorithm. It checks whether allocating resources to a process will keep the system in a safe state.

It is called Banker's Algorithm because it works like a bank that gives loans only when it can ensure that all customers can eventually be served.



Example 1: Banker's Algorithm

Consider 5 processes and 3 types of resources: A, B and C.

Step 1: Given data

Total resources:

\- A = 10

\- B = 5

\- C = 7



Allocation matrix: Resources currently allocated to each process.

Process	A	B	C

P0	0	1	0

P1	2	0	0

P2	3	0	2

P3	2	1	1

P4	0	0	2



Maximum matrix: Maximum resources each process may require.

Process	A	B	C

P0	7	5	3

P1	3	2	2

P2	9	0	2

P3	2	2	2

P4	4	3	3

Step 2: Calculate the Need matrix

Formula:

\\\[

\\text{Need}=\\text{Maximum}-\\text{Allocation}

\\]



For P0:

\- A: \\(7-0=7\\)

\- B: \\(5-1=4\\)

\- C: \\(3-0=3\\)

Therefore, P0 needs (7, 4, 3).

Calculate the same for every process:

Process	A	B	C

P0	7	4	3

P1	1	2	2

P2	6	0	0

P3	0	1	1

P4	4	3	1

Step 3: Calculate Available resources

Total resources = (10, 5, 7).

Total allocated:

\- A: \\(0+2+3+2+0=7\\)

\- B: \\(1+0+0+1+0=2\\)

\- C: \\(0+0+2+1+2=5\\)

Therefore:

\\\[

\\text{Available}=\\text{Total}-\\text{Allocated}

\\]



\\\[

(10,5,7)-(7,2,5)=\\boxed{(3,3,2)}

\\]



Initially, Available = (3, 3, 2).

Step 4: Check each process step by step

Rule:

A process can finish if

\\\[

\\text{Need}\\leq\\text{Available}

\\]



Compare each resource type separately.

First: Select P1

Available = (3, 3, 2)

P1 Need = (1, 2, 2)

Compare: \\(1\\leq3,\\;2\\leq3,\\;2\\leq2\\).

So P1 can finish. Add its Allocation (2, 0, 0) back:

\\\[

(3,3,2)+(2,0,0)=\\boxed{(5,3,2)}

\\]





Second: Select P3

Available = (5, 3, 2)

P3 Need = (0, 1, 1)

Since all needs are available, P3 can finish.

\\\[

(5,3,2)+(2,1,1)=\\boxed{(7,4,3)}

\\]





Third: Select P4

Available = (7, 4, 3)

P4 Need = (4, 3, 1)

Since \\(4\\leq7,\\;3\\leq4,\\;1\\leq3\\), P4 can finish.

\\\[

(7,4,3)+(0,0,2)=\\boxed{(7,4,5)}

\\]





Fourth: Select P0

Available = (7, 4, 5)

P0 Need = (7, 4, 3)

Since all needs are available, P0 can finish.

\\\[

(7,4,5)+(0,1,0)=\\boxed{(7,5,5)}

\\]





Fifth: Select P2

Available = (7, 5, 5)

P2 Need = (6, 0, 0)

P2 can finish.

\\\[

(7,5,5)+(3,0,2)=\\boxed{(10,5,7)}

\\]





Step 5: Final answer

The safe sequence is:

\\\[

\\boxed{P1\\rightarrow P3\\rightarrow P4\\rightarrow P0\\rightarrow P2}

\\]



All five processes can finish, so the system is in a safe state.



2\. Resource Allocation Graph Algorithm

The Resource Allocation Graph (RAG) Algorithm is a deadlock avoidance algorithm that uses a graph to represent processes, resources and their relationships.

It is generally used when each resource type has only one instance.

Step 1: Understand the symbols

P1



Process

A circle represents a process, such as P1 or P2.







R1



Resource

A square represents a resource, such as a printer or scanner.







Request edge: Process → Resource

The process is requesting the resource.







Assignment edge: Resource → Process

The resource has been allocated to the process.







A claim edge, usually drawn as a dashed arrow from a process to a resource, indicates that the process may request that resource in the future.

Step 2: Example of the RAG Algorithm

Suppose we have two processes, P1 and P2, and three resource types:

\- R1: Printer

\- R2: Scanner

\- R3: Disk

Each resource has one instance.

Initially:

\- P1 holds R1.

\- P2 holds R3.

\- R2 is free.

\- P1 may need R3 and R2.

\- P2 may need R2.

The graph contains these relationships:

Current graph before allocation

P1

R3

P2



P1 may request R3, which is allocated to P2.

P2

R2



P2 may request R2, which is currently free.





Step 3: Check whether granting a request is safe

Suppose P1 requests R2.

The operating system checks the graph before allocating R2 to P1.

If R2 is allocated to P1, the assignment edge becomes:

\\\[

R2\\rightarrow P1

\\]



Now consider the following existing or potential edges:

\\\[

P1\\rightarrow R3\\rightarrow P2\\rightarrow R2

\\]



Adding the assignment edge \\(R2\\rightarrow P1\\) would create a cycle:

\\\[

P1\\rightarrow R3\\rightarrow P2\\rightarrow R2\\rightarrow P1

\\]



Cycle detected



The operating system does not grant the request immediately, because the resulting graph would contain a cycle. It postpones the allocation to avoid entering an unsafe state.



The cycle here uses claim edges to represent possible future requests. That is why a cycle in this avoidance check indicates an unsafe allocatio



5\. Advantages

Prevents the system from entering an unsafe state.



Allows more flexible allocation than strict prevention in many cases.



Improves resource utilization when resource needs are predictable.



6\. Disadvantages

Maximum resource requirements must be known in advance.



The system must check resource requests.



Checking adds computational overhead.



Processes may have to wait even when resources are currently available.



Conclusion

Deadlock avoidance checks the safety of resource allocation before granting requests. Banker’s Algorithm is a major technique used to ensure that the system remains in a safe state.



6\. Deadlock Detection (10 Marks)

Definition

Deadlock detection is a technique in which the operating system allows resource allocation and checks periodically whether a deadlock has occurred.



Unlike prevention and avoidance, detection does not guarantee that deadlock will never occur.



1\. Need for deadlock detection

Resources can be allocated without strict prevention rules.



Processes can run concurrently.



Deadlock can be identified after it occurs.



Recovery can be performed only when necessary.



2\. Detection with a single instance of each resource type



When each resource type has only one instance, deadlock is detected using a Wait-for Graph.

Example

Suppose there are 3 processes: P1, P2 and P3.

\- P1 holds R1 and waits for R2, held by P2.

\- P2 holds R2 and waits for R3, held by P3.

\- P3 holds R3 and waits for R1, held by P1.

Wait-for Graph

\\\[

P1\\rightarrow P2\\rightarrow P3\\rightarrow P1

\\]





A cycle exists in the graph. Therefore, deadlock has occurred among P1, P2 and P3.

Remember: Single resource instance + cycle in Wait-for Graph = Deadlock.



3\. Detection with multiple instances of resource types

The operating system uses the following information:



Available: Number of available instances of each resource type.



Allocation: Resources currently allocated to each process.



Request: Additional resources currently requested by each process.



The detection algorithm works as follows:



Initialize a temporary vector Work with the Available vector.



Mark processes with no allocated resources as finished; other processes are initially unfinished.



Find an unfinished process whose current request can be satisfied by Work.



Assume that process finishes and releases its allocated resources. Add its allocation to Work.



Repeat until no more processes can be marked finished.



Any remaining unfinished processes indicate deadlock under the algorithm's assumptions.



4\. Advantages of deadlock detection

Resources can be allocated more freely.



The system can identify processes involved in deadlock.



Strict prevention rules are not required.



It can be useful when deadlocks occur infrequently.



5\. Disadvantages

Detection requires additional processing.



Deadlock may reduce system performance before it is detected.



Frequent checks can be expensive.



Delayed detection may affect many processes.



6\. When should detection be performed?

Detection may be performed:



At regular time intervals.



When CPU utilization drops significantly.



When a process waits for a long time.



When resource usage indicates a possible deadlock.



Conclusion

Deadlock detection identifies deadlocks after they occur. Wait-for graphs are useful for single-instance resource types, while detection algorithms using allocation and request data are used for multiple instances.



7\. Recovery from deadlock is the process of removing a deadlock after it has been detected so that the affected processes can continue execution.

The two main recovery methods are process termination and resource preemption. Rollback may also be used where supported.

1\. Process termination

The operating system terminates one or more processes to break the deadlock.

There are two approaches:

a) Abort all deadlocked processes

All processes involved in the deadlock are terminated.

Advantages:

\- Simple to implement.

\- Quickly releases their resources.

Disadvantages:

\- All work performed by those processes may be lost.

\- Restarting all processes ma y be expensive.

b) Abort one process at a time

The operating system terminates one process at a time until the deadlock is eliminated.

Advantages:

\- Fewer processes may need to be terminated.

\- Work from unaffected processes can be preserved.

Disadvantages:

\- The system may need to run detection again after each termination.

\- Recovery may take longer.

2\. Resource preemption

Resource preemption involves taking a resource from one process and giving it to another to break the deadlock.

The operating system must consider three issues:

a) Selecting a victim

Choose the process from which to take resources. The selection may depend on:

\- Process priority.

\- Number and type of resources held.

\- Amount of work completed.

\- Cost of restarting the process.

b) Rollback

The affected process may be returned to a previously saved safe state and restarted later.

c) Starvation

A process may repeatedly lose its resources and never finish. The system can prevent starvation by considering how often a process has already been selected as a victim.

3\. Rollback

Rollback restores a process to an earlier checkpoint.

Example: A database transaction may be rolled back to a saved state, releasing locks that contribute to deadlock.

Rollback is useful only when the application and system support suitable checkpoints and restoration.

4\. Advantages of recovery

\- Removes existing deadlocks.

\- Restores normal system operation.

\- Allows resources to be reused.

\- Can preserve unaffected processes.

5\. Disadvantages of recovery

\- Some completed work may be lost.

\- Restarting processes takes time.

\- Selecting victims is difficult.

\- Repeated preemption may cause starvation









1\. Critical Section Problem (10 Marks)

Definition

Process synchronization is a technique used by an operating system to coordinate multiple processes that access shared resources. It prevents problems caused by simultaneous access to shared data.



independent process : execution of one  process doesn't affect the other process



cooperative process : process that can affect the other process execution



A critical section is a part of a program where a process accesses shared data or resources, such as a shared variable, file, or memory location.



The critical section problem is to design a protocol that allows processes to share resources safely without data inconsistency.



Structure of a process

A process is divided into four sections:



Entry Section

Critical Section

Exit Section

Remainder Section



Entry section: The process requests permission to enter the critical section.



Critical section: The process accesses shared data or resources.



Exit section: The process releases permission to enter the critical section.



Remainder section: The process performs other operations that do not require the shared resource.



Example

Suppose two processes, P1 and P2, increment a shared variable count, initially set to 5.



Both processes execute:



count = count + 1

This operation involves reading, incrementing, and writing the value.



If both processes read 5 before either writes the result, both may write 6. The final value becomes 6 instead of the expected 7. This is called a race condition.



Synchronization prevents this problem by controlling access to the shared variable.



Three requirements of a solution

1\. Mutual Exclusion

Only one process can execute inside the critical section for a particular shared resource at a time.



2\. Progress

If no process is inside the critical section and some processes want to enter, the selection of the next process must not be postponed indefinitely.



3\. Bounded Waiting

After a process requests entry into the critical section, there must be a limit on how many times other processes can enter before it gets its turn.



Advantages

Prevents race conditions.



Maintains data consistency.



Allows safe sharing of resources.



Improves the reliability of concurrent programs.



Conclusion

The critical section problem deals with coordinating processes that access shared resources. A correct solution must satisfy mutual exclusion, progress, and bounded waiting.



2\. Peterson’s Solution (10 Marks)

Definition

Peterson’s solution is a software-based synchronization algorithm that provides mutual exclusion for two processes sharing a critical section.



It uses two shared variables: flag and turn.



Shared variables

flag\[2]: Indicates whether a process wants to enter the critical section.



turn: Indicates which process should get priority when both processes want to enter.



Working principle :



A process sets its flag to true to indicate that it wants to enter.



It gives the other process priority by assigning the turn variable.



If the other process also wants to enter and it has priority, the current process waits.



When the other process leaves the critical section, the waiting process can enter.



On leaving, a process sets its flag to false.



Example

Suppose both P0 and P1 want to enter the critical section at the same time.



P0 sets flag\[0] = true.



P1 sets flag\[1] = true.



Both update turn.



The final value of turn determines which process waits.



One process enters the critical section while the other waits.



When the first process exits, the waiting process proceeds.



Thus, both processes do not enter the critical section simultaneously.



Requirements satisfied

Requirement



Explanation



Mutual Exclusion



Both processes cannot enter simultaneously.



Progress



If only one process wants to enter, it can proceed.



Bounded Waiting



A waiting process cannot be bypassed indefinitely under the algorithm's assumptions.



Advantages

Simple software-based solution.



Does not require special hardware instructions.



Demonstrates the principles of mutual exclusion.



Satisfies the three critical-section requirements in its classical model.



Disadvantages

Works for only two processes.



Uses busy waiting, which wastes CPU time.



Its classical correctness assumes suitable atomic memory operations and memory ordering; ordinary modern implementations may require additional guarantees.



Conclusion

Peterson’s solution is an important theoretical algorithm for process synchronization. It uses flag and turn to coordinate two processes and provide mutual exclusion.



\*\*3. Synchronization Hardware (\*\*10 Marks)



Definition :

&#x20;   Synchronization hardware refers to special processor instructions and hardware mechanisms used to control access to shared data in multiprocessor and multitasking systems.



These mechanisms make certain operations atomic, meaning they execute as one indivisible operation.



They are used to implement locks, semaphores, and other synchronization mechanisms.



Need for synchronization hardware

When multiple processes or threads access shared data at the same time, race conditions may occur. Ordinary read and write instructions may be interrupted or interleaved.



Hardware synchronization instructions help the operating system coordinate access safely.



Important hardware techniques

1\. Disabling interrupts

On a single-processor system, the operating system may disable interrupts briefly while executing a critical section.



Working:



Disable interrupts.



Execute the critical section.



Re-enable interrupts.



Limitation: This is generally privileged operating-system functionality. It is not a general solution for multiprocessor systems because disabling interrupts on one CPU does not stop other CPUs from accessing shared data.



2\. Test-and-Set instruction

The TestAndSet instruction reads the old value of a lock and sets the lock to true atomically.





If the lock is already set, the process continues waiting. If the lock was free, the process acquires it.



3\. Compare-and-Swap (CAS)

Compare-and-Swap compares a memory value with an expected value. If they match, it replaces the value with a new one atomically.



Conceptually:



CompareAndSwap(address, expected, new\_value)

It is widely used to implement locks and other concurrent data structures.



4\. Swap instruction

The Swap instruction atomically exchanges the values of two variables, often a shared lock and a local variable.



It can be used to acquire a lock without allowing two processes to acquire the same lock simultaneously.



Advantages

Provides atomic operations.



Helps implement mutual exclusion.



Supports synchronization on multiprocessor systems.



Forms the foundation of many higher-level synchronization mechanisms.



Disadvantages

Busy waiting can waste CPU time.



Incorrect use may cause deadlock or starvation.



Hardware instructions alone do not automatically solve every synchronization problem.



Low-level synchronization is difficult to implement correctly.



Conclusion

Synchronization hardware uses atomic instructions such as Test-and-Set, Compare-and-Swap, and Swap to coordinate concurrent processes. These mechanisms are commonly used to build mutex locks and semaphores.



4\. Mutex Locks (10 Marks)

Definition

A mutex (mutual exclusion) lock is a synchronization mechanism that allows only one process or thread at a time to access a protected critical section.



A thread must acquire the lock before entering the critical section and release it after completing its work.



Basic operations

Acquire: Attempts to obtain the lock.



Release: Unlocks the resource so another thread can acquire it.

Example

Consider two threads updating a shared bank account balance.



mutex.lock()



balance = balance + 100



mutex.unlock()

If both threads execute this code, the mutex ensures that only one thread updates the balance at a time. The second thread must wait until the first thread releases the mutex.



Types of waiting

1\. Busy-waiting mutex

The thread repeatedly checks whether the lock is available.



This is also called a spinlock when implemented as a spinning lock.



2\. Blocking mutex

If the lock is unavailable, the operating system can block the thread instead of making it continuously check the lock.



The thread is awakened when it may acquire the lock.



Advantages

Simple to understand and implement.



Protects shared resources.



Prevents race conditions.



Blocking mutexes can avoid wasting CPU time during long waits.



Disadvantages

Incorrect locking and unlocking may cause deadlock.



A thread may wait for a long time.



Busy-waiting locks waste CPU time if the waiting period is long.



Mutexes require careful handling of ownership and lock order.



Conclusion

Mutex locks provide mutual exclusion by allowing only one thread at a time to access a protected critical section. They are commonly used to protect shared variables, files, and data structures.



5\. Semaphores (10 Marks)

Definition

A semaphore is a synchronization tool used to control access to shared resources and coordinate the execution of processes or threads.



A semaphore is an integer-like synchronization variable accessed through atomic operations.



The two basic operations are wait() and signal().



Semaphore operations

1\. wait() operation

Also known as P() or down().



It attempts to decrease the semaphore value. If no resource is available, the process may have to wait.



2\. signal() operation

Also known as V() or up().



It increases the semaphore value or wakes a waiting process, depending on the implementation.



These operations must be performed atomically.



Types of semaphores

1\. Binary semaphore

A binary semaphore typically has values 0 and 1.



It can be used to control access to a shared resource or to signal an event between threads.



2\. Counting semaphore

A counting semaphore can represent multiple available instances of a resource.



For example, if a system has three identical printers, a counting semaphore initialized to 3 can control access to them.



Example: Printer management

Suppose there are three printers in a computer laboratory.



Working:



Initially, the semaphore value is 3.



The first process obtains a printer.



The second and third processes obtain the remaining printers.



A fourth process must wait until a printer becomes available.



When a process finishes, it signals the semaphore.



The waiting process can then obtain the released printer.



Thus, the semaphore ensures that no more than three processes use printers simultaneously.



Advantages

Controls access to limited resources.



Supports synchronization between processes.



Can manage multiple instances of a resource.



Useful for solving producer–consumer and similar problems.



Disadvantages

Incorrect ordering of wait() and signal() may cause deadlock.



Missing a signal may leave processes waiting indefinitely.



Semaphores can be difficult to debug.



Incorrect semaphore usage can lead to race conditions.



Conclusion

Semaphores coordinate processes and manage shared resources through atomic wait() and signal() operations. Binary semaphores are used for binary synchronization, while counting semaphores manage multiple resource instances.



6\. Monitors (10 Marks)

Definition

A monitor is a high-level synchronization construct that combines shared data, procedures that operate on the data, and synchronization mechanisms into one unit.



A monitor ensures that only one process or thread at a time executes inside its procedures.



Monitors simplify synchronization by managing mutual exclusion automatically.



Components of a monitor

Shared variables: Data shared by the participating processes.



Monitor procedures: Functions that access and modify the shared data.



Initialization code: Sets the initial values of the shared variables.



Condition variables: Allow processes to wait until a particular condition becomes true.



Condition-variable operations

wait(): Suspends the calling process until it can continue.



signal(): Wakes a process waiting on that condition, if one exists.



The exact behavior of signal() depends on the monitor's synchronization semantics.



Example: Bounded buffer

A bounded buffer has a limited capacity. A producer inserts items, and a consumer removes them.



The producer must wait when the buffer is full. The consumer must wait when the buffer is empty.



Working

A producer calls insert().



If the buffer is full, the producer waits on notFull.



Otherwise, the producer inserts an item.



The producer signals notEmpty, allowing a waiting consumer to proceed.



A consumer calls remove().



If the buffer is empty, the consumer waits on notEmpty.



After removing an item, the consumer signals notFull.



The monitor coordinates access to the buffer and prevents simultaneous execution of its procedures.



Advantages

Provides automatic mutual exclusion.



Easier to understand than low-level semaphore programming.



Groups shared data and operations together.



Condition variables support convenient process coordination.



Reduces some synchronization errors.



Disadvantages

Requires language or runtime support.



Can introduce waiting and scheduling overhead.



Incorrect condition handling can still cause synchronization problems.



The behavior of condition-variable signaling differs across implementations.



Conclusion

Monitors are high-level synchronization mechanisms that combine shared data, procedures, and condition variables. They simplify safe access to shared resources and are useful for problems such as the bounded-buffer problem.

