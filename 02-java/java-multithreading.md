# Java Multithreading

## Process vs. thread

A `process` is a running program, like your Java application. It has its own memory. A thread is a single path of execution inside that process. Every Java program starts with one `thread`, the `main thread`, which runs your `main()` method.

---

## Multithreading

`Multithreading` means creating `extra threads` so that several tasks run concurrently within the same program.

**_Think of a restaurant kitchen. The kitchen is the process. Each cook is a thread. One cook doing everything (chop, boil, fry, plate) one step at a time is slow. Several cooks working in parallel finish much faster. But they share the same fridge, stove, and knives (shared memory). If two cooks grab the same pan at the same moment, there’s trouble. Most of multithreading is about getting that speed while avoiding that trouble._**

### Why use it?

- Responsiveness: a UI or server keeps responding while heavy work happens in the background.
- Performance: modern CPUs have multiple cores, and threads let you use all of them.
- Waiting efficiently: while one thread waits for a file, database, or network call, others keep working.

---

## Creating threads (3 ways)

### Way 1: Extend `Thread`

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();   // starts a NEW thread, which calls run()
    }
}
```

---

### Way 2: Implement Runnable (preferred)

- This is better because Java allows only single inheritance. If you extend Thread, your class can’t extend anything else. It also separates the task (what to do) from the thread (who does it).

```java
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task running");
    }
}

Thread t = new Thread(new MyTask());
t.start();
```

---

### Way 3: Lambda (shortest, most common today)

```java
Thread t = new Thread(() -> System.out.println("Hello from a thread!"));
t.start();
```

- Thread → `java.lang.Thread`
- Runnable → `java.lang.Runnable`

### ⚠️ Classic beginner mistake: `start()` vs `run()`

- `t.start()` creates a new thread, and that new thread calls `run()`.
- `t.run()` just calls the method like any normal method, on the current thread. No new thread is created.

Always call `start()`.

---

## The thread lifecycle

A thread moves through these states over its life:

![thread lifecycle](../assets/java-thread-lifecycle.png)

1. A thread is `NEW` when you **_create the object_**.
2. becomes `RUNNABLE` after `start()`.
3. and is `TERMINATED` when **_`run()` finishes_**.

While running, it can step aside temporarily into the waiting states and then come back. You can click any state for more detail.

1. Blocked.
2. Waiting.
3. Timed waiting.

---

## Useful thread methods

```java
Thread t = new Thread(() -> {
    for (int i = 1; i <= 3; i++) {
        System.out.println("Worker: " + i);
        try {
            Thread.sleep(500);        // pause this thread for 500 ms
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}, "Worker-1");                       // give the thread a name

t.start();
t.join();                             // main thread WAITS here until t finishes
System.out.println("Worker done, main continues");
```

- `Thread.sleep(ms)` pauses the current thread.
- `t.join()` makes the calling thread wait until t finishes. Without it, main might print “done” before the worker even starts.
- `Thread.currentThread()` gives you the thread that is running this code.
- `t.setDaemon(true)` marks a background thread that won’t keep the JVM alive. The JVM exits when only daemon threads remain.
- `t.interrupt()` politely asks a thread to stop. The thread checks `isInterrupted()` or catches `InterruptedException`.

Important: the order in which threads run is **not guaranteed**. The operating system’s scheduler decides. Run the same program twice and the output order may differ. This is normal.

---

## The big problem: race conditions

Here is where things get tricky. Two threads each increment a shared counter 10,000 times:

```java
class Counter {
    int count = 0;
    void increment() { count++; }
}

Counter c = new Counter();
Thread t1 = new Thread(() -> { for (int i = 0; i < 10000; i++) c.increment(); });
Thread t2 = new Thread(() -> { for (int i = 0; i < 10000; i++) c.increment(); });

t1.start();
t2.start();

t1.join();

t2.join();
System.out.println(c.count);   // Expected 20000... but you'll often get less!
```

Why does this happen? count++ looks like one step, but it’s actually three:

1. Read count (say it’s 5).
2. Add 1, giving 6.
3. Write 6 back.

If both threads read 5 at the same moment, both write 6. One increment is lost. This is a race condition: the result depends on the unlucky timing of threads.

---

## Fixing Race Conditions (x ways)

### Way 1: Fixing it with `synchronized`

`synchronized` ensures only one thread at a time can run that code on the same object:

```java
class Counter {
    int count = 0;
    synchronized void increment() { count++; }
}
```

Now the result is always 20,000. **_Every Java object has an `internal lock` (also called a `monitor`). A thread must acquire the lock to enter a synchronized method. Other threads trying to enter wait in the `BLOCKED` state_**.

You can also lock just a small block instead of a whole method, which is often better for performance:

```java
void increment() {
    synchronized (this) {
        count++;
    }
}
```

---

### Way 2: Using `Lock` interface (`ReentrantLock`)

Explicit locks (`java.util.concurrent.locks`) give more control, such as trying to **_acquire a lock with a `timeout`_**:

```java
import java.util.concurrent.locks.ReentrantLock;

class Counter {
    private int count = 0;
    private final ReentrantLock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();  // ALWAYS unlock in finally.
        }
    }
}
```

---

### Way 3: Using `Atomic Classes`

Java provides atomic classes in `java.util.concurrent.atomic`.

Examples:

- AtomicInteger
- AtomicLong
- AtomicBoolean
- AtomicReference

These are fast and simple for single-variable updates.

```java
import java.util.concurrent.atomic.AtomicInteger;

class Counter {
    private AtomicInteger count = new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();    // thread-safe, no synchronized needed.
    }
}
```

---

### Way 4: Visibility and `volatile`

There’s a second, subtler problem. **_For speed, each CPU core may `cache variables`, so one thread might not see a change made by another:_**

The volatile keyword ensures visibility of changes between threads.

```java
class SharedData {
    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {
        while (running) {
            // Execute task
        }
    }
}
```

Important: volatile does not make compound operations atomic.

For example:

```java
volatile int count = 0;

count++; // Still NOT thread-safe
```

Without volatile, the worker thread might never notice that running became false and loop forever. volatile guarantees every thread reads the latest value.

Remember: volatile fixes visibility, not atomicity. `volatile int count; count++;` is still unsafe. Use synchronized or atomic classes for that.

Because increment involves read, modify and write operations.

**_And volatile only fixes the read, by making latest value available._**

---

### Way 5: Thread-safe collections

Instead of using normal collections in multithreaded applications, use concurrent collections.

A normal ArrayList or HashMap can get corrupted when multiple threads modify it. Use the concurrent versions instead:

- `ConcurrentHashMap` instead of HashMap.
- `CopyOnWriteArrayList` for lists that are read often and modified rarely.
- BlockingQueue (e.g. `LinkedBlockingQueue`) for producer–consumer setups, where one thread puts work in and another takes it out.

| Normal Collection | Thread-Safe Alternative |
| ----------------- | ----------------------- |
| HashMap           | ConcurrentHashMap       |
| ArrayList         | CopyOnWriteArrayList    |
| HashSet           | CopyOnWriteArraySet     |
| Queue             | ConcurrentLinkedQueue   |
| BlockingQueue     | LinkedBlockingQueue     |

---

### Way 6: Using ThreadLocal

When each thread needs its own independent copy of a variable, use ThreadLocal.

```java
class UserContext {
    private static final ThreadLocal<String> user =
            new ThreadLocal<>();

    public static void setUser(String name) {
        user.set(name);
    }

    public static String getUser() {
        return user.get();
    }
}
```

This avoids sharing mutable state between threads.

For thread pools, remember to call `remove()` when the thread-specific value is no longer needed.

---

## `Deadlock`: the danger of locks

A deadlock happens when two threads each hold a lock the other needs. Neither can proceed, forever.

```java
// Thread 1: lock(A) → then tries lock(B)
// Thread 2: lock(B) → then tries lock(A)
// Both wait for each other forever.
```

### Four necessary conditions for deadlock

According to the Coffman conditions, deadlock requires all four conditions:

| Condition        | Explanation                                        |
| ---------------- | -------------------------------------------------- |
| Mutual Exclusion | Only one thread can hold a lock at a time.         |
| Hold and Wait    | A thread holds one lock while waiting for another. |
| No Preemption    | A lock cannot be forcibly taken away.              |
| Circular Wait    | Threads wait for each other in a cycle.            |

### How to prevent deadlock in Java

1. The simplest prevention: always acquire multiple locks in the same order everywhere in your code (e.g. always A before B).

2. Avoid unnecessary nested locks
   - Instead of acquiring multiple locks simultaneously, redesign the code to minimize the time locks are held.

3. `tryLock()` with a timeout
   - With synchronized, a thread waits forever for a lock. With `ReentrantLock.tryLock()`, a thread can say “I’ll wait at most 1 second. If I don’t get it, I’ll give up and release what I’m holding.”

4. Use higher-level concurrency utilities
   - Java provides utilities such as:
     - ExecutorService
     - BlockingQueue
     - ConcurrentHashMap
     - Semaphore

   These can reduce the need for manually managing multiple locks.

---

### Deadlock vs Race Condition vs Starvation

| Concept        | Meaning                                                                |
| -------------- | ---------------------------------------------------------------------- |
| Race Condition | Multiple threads access shared data and produce unpredictable results. |
| Deadlock       | Threads wait forever for locks held by one another.                    |
| Starvation     | A thread continuously fails to get CPU time or required resources.     |
| Livelock       | Threads keep responding to each other but make no progress.            |

---

## Thread pools with `ExecutorService` (what you’ll use in real code)

- Creating a new Thread for every task is expensive and hard to manage. In real applications you use a thread pool: a fixed group of reusable threads that pick tasks from a queue.

- A `Thread Pool` is a collection of reusable worker threads that execute multiple tasks without creating a new thread for every task.

- Java provides the `ExecutorService` framework to manage thread pools efficiently.

Without a thread pool:

- Create 1,000 threads.
- Each thread consumes memory and system resources.
- Thread creation and destruction introduce overhead.
- Too many threads can reduce performance.

With a thread pool:

- Create a fixed number of worker threads.
- Submit 1,000 tasks to the pool.
- Worker threads execute tasks one by one as they become available.
- Threads are reused.

### What is ExecutorService?

`ExecutorService` is an `interface` in `java.util.concurrent` that **_manages asynchronous task execution_**.

It provides methods to:

- Create and manage thread pools.
- Submit tasks for execution.
- Execute multiple tasks concurrently.
- Retrieve task results.
- Shut down the thread pool gracefully.

### Types of Thread Pools in Java

1. FixedThreadPool
2. CachedThreadPool
3. SingleThreadExecutor
4. ScheduledThreadPool

### Important ExecutorService methods

| Method               | Purpose                                                      |
| -------------------- | ------------------------------------------------------------ |
| `execute()`          | Executes a Runnable task                                     |
| `submit()`           | Submits a task and returns Future                            |
| `shutdown()`         | Stops accepting new tasks                                    |
| `shutdownNow()`      | Attempts to interrupt running tasks and returns queued tasks |
| `awaitTermination()` | Waits for termination                                        |
| `invokeAll()`        | Executes multiple Callable tasks                             |
| `invokeAny()`        | Returns the result of one successfully completed task        |

---

## Runnable vs Callable

| Runnable                                 | Callable                     |
| ---------------------------------------- | ---------------------------- |
| Does not return a result                 | Returns a result             |
| Cannot throw checked exceptions directly | Can throw checked exceptions |
| Uses run()                               | Uses call()                  |
| Used with execute/submit                 | Used with submit             |

---

## What is Future?

Future represents the result of an asynchronous computation.

| Method        | Purpose                               |
| ------------- | ------------------------------------- |
| get()         | Retrieves result; blocks if not ready |
| isDone()      | Checks whether task is complete       |
| cancel()      | Attempts to cancel execution          |
| isCancelled() | Checks cancellation status            |

The `get()` method blocks until the task completes.

---

## Virtual threads (Java 21+)

Traditional (“platform”) threads are heavy. Each one maps to an OS thread, so you can only have a few thousand. `Java 21` introduced virtual threads: lightweight threads managed by the JVM. You can create millions of them, which is great for servers handling many requests that spend most of their time waiting on I/O.

```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> {
            Thread.sleep(1000);
            return null;
        });
    }
}
```

---

## What is a Semaphore?

`Semaphore` controls how many threads can access something at the same time.

- It holds a fixed number of `permits`.
- A thread must take a permit before entering, and return it when done.
- If no permits are left, the thread waits.

It’s part of `java.util.concurrent`.

Imagine a parking lot with 3 spaces and a guard at the gate holding 3 passes.

- A car arrives and takes a pass, then parks. Now 2 passes are left.
- When all 3 passes are taken, the next car must wait at the gate.
- When a car leaves, it returns its pass, and a waiting car can now enter.

**_That’s exactly a semaphore. The passes are called permits. A semaphore controls how many threads can do something at the same time._**

### How it differs from a lock

- A `lock (synchronized / ReentrantLock)` allows only 1 thread at a time.
- A `semaphore` allows **_N threads at a time_**, where you choose N.

So a lock is like a single-person bathroom. A semaphore is like a parking lot with N spaces.

### The two main methods

- `acquire()` takes a permit. If none are left, the thread waits until one is returned.
- `release()` gives a permit back, so a waiting thread can proceed.

```java
// Suppose your database can only handle 3 connections at a time, but 10 threads want to use it:

Semaphore dbPermits = new Semaphore(3);   // 3 permits = 3 at a time

Runnable task = () -> {
    String name = Thread.currentThread().getName();
    try {
        dbPermits.acquire();              // take a permit (or wait)
        try {
            System.out.println(name + " is using the database");
            Thread.sleep(1000);           // pretend to do DB work
        } finally {
            dbPermits.release();          // ALWAYS return the permit
            System.out.println(name + " is done");
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
};

ExecutorService pool = Executors.newFixedThreadPool(10);
for (int i = 0; i < 10; i++) pool.submit(task);
pool.shutdown();
```

### Main methods

- `acquire()`: take a permit, or wait if none are free.
- `release()`: return a permit.
- `tryAcquire()`: try to take a permit; returns false right away if none are free.
- `tryAcquire(2, TimeUnit.SECONDS)`: wait at most 2 seconds, then give up.
- `availablePermits()`: how many permits are free right now.

### Where it’s used in real projects

- `Limiting access to a limited resource`: database connections, file handles, or a printer.
- `Rate limiting`: for example, allowing only 5 simultaneous calls to an external API so you don’t overload it or get blocked.
- `Controlling load`: preventing too many heavy tasks from running at once and using up all memory.

### How to avoid waiting forever?

Use `tryAcquire()` with a timeout.

### Can a semaphore cause deadlock?

Answer: Yes. Incorrect permit acquisition/release, nested resource acquisition, or circular waiting involving multiple semaphores can cause deadlocks.

---

## What is a Mutex?

`Mutex` stands for **_Mutual Exclusion_**. It’s a lock that allows only one thread at a time to run a piece of code or use a shared resource.

- A thread locks the mutex before entering.
- Other threads trying to enter must wait.
- When the thread is done, it unlocks, and the next thread can enter.

Java has no class named Mutex. Instead, these tools act as a mutex:

- The `synchronized` keyword
- `ReentrantLock` (from `java.util.concurrent.locks`)

### What is a mutex?

A lock that allows only one thread at a time into a critical section.

### How do you implement it in Java?

Using synchronized or ReentrantLock.

### `synchronized` vs. `ReentrantLock`?

synchronized is simpler and auto-unlocks; ReentrantLock adds tryLock, timeouts, fairness, and interruptible waiting, but you must unlock manually.

### What is a critical section?

The part of code that accesses shared data and must be run by only one thread at a time.

### Mutex vs. binary semaphore?

Both allow only one thread at a time, but a mutex has ownership: only the thread that locked it can unlock it, and in Java it’s reentrant. A binary semaphore has no owner, so any thread can release it, which makes it useful for signaling between threads but riskier for protecting data. For mutual exclusion I’d use a mutex like ReentrantLock or synchronized; for signaling I’d use a semaphore.

---

## What is Starvation?

Starvation happens when a thread waits for a very long time (or forever) to get a resource.

### Common causes

- `Unfair locks`: by default, synchronized and ReentrantLock don’t guarantee order. A newly arrived thread can grab the lock before one that has been waiting for a long time.
- `Thread priorities`: high-priority threads may keep getting CPU time while low-priority threads rarely run.
- `Long-held locks`: a thread holds a lock for a long time, so others keep waiting.
- `Greedy threads`: a thread repeatedly releases and immediately re-acquires a lock, giving others little chance.
- `Many readers, one writer`: in read-write locks, a constant stream of readers can keep a writer waiting forever.

### How to avoid starvation

1. `Use fair locks`: waiting threads get the lock in first come, first served order.

2. `Keep locked sections short`: lock only the lines that touch shared data, so others get their turn sooner.

3. `Don’t rely on thread priorities`: avoid `setPriority()` for correctness. Priority behavior depends on the operating system.

4. `Use thread pools and concurrent tools`: `ExecutorService` queues tasks in order, and `ConcurrentHashMap`, atomic classes, and `BlockingQueue` reduce manual locking.

5. `Use timeouts`: `tryLock(timeout)` lets a thread give up and handle the situation instead of waiting forever.

---

## What is a Livelock?

A `livelock` happens when threads are not blocked and keep actively running, but they keep reacting to each other in a way that means no one makes progress.

- Threads are busy (using CPU), unlike deadlock where they sit still.
- But their work goes nowhere, because they keep undoing or repeating the same steps.

Analogy: two people meet in a narrow hallway. Both politely step aside to the same side, then both step to the other side, again and again. Both are moving, but nobody gets past.

---

## wait(), notify(), notifyAll(), and sleep()

### Quick overview

- `sleep(1000)`: pause the current thread for a fixed time.
- `wait()`: pause the thread until another thread signals it.
- `notify()`: wake up one waiting thread.
- `notifyAll()`: wake up all waiting threads.

### Analogy

- `sleep(1000)` is like setting an alarm: “wake me in 5 minutes.”
- `wait()` is like waiting at a restaurant counter: “wake me when my food is ready.”
- `notify()` is the waiter calling one customer.
- `notifyAll()` is the waiter announcing to everyone waiting.

- `Thread.sleep(1000);`: It’s a **_static method_** of the `Thread class`.
- `wait()`, `notify()`, `notifyAll()`: methods of the `Object class`.

| sleep()                                                                      | wait()                                                                                                                                                                        |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Does NOT release the lock if the thread holds one. Other threads still wait. | Releases the lock while waiting, so other threads can enter.                                                                                                                  |
| Can be called anywhere; no lock needed.                                      | Must be called inside a synchronized block on the same object, otherwise Java throws IllegalMonitorStateException.                                                            |
| Wakes up automatically after the time ends.                                  | Wakes up when another thread calls notify() / notifyAll() on the same object (or a timeout if you use wait(ms)). After waking, it must re-acquire the lock before continuing. |

| notify()                               | notifyAll()                                                           |
| -------------------------------------- | --------------------------------------------------------------------- |
| wakes one **_random_** waiting thread. | wakes all waiting threads; they then compete for the lock one by one. |

- Neither releases the lock immediately. The lock is released when the synchronized block ends.

### Why are wait()/notify() in Object, not Thread?

Because they work with an object’s lock, and every object in Java has a lock.

### Why must wait() be inside synchronized?

The thread must own the object’s lock to release it and wait; otherwise IllegalMonitorStateException is thrown.

### Why use `while` instead of `if` with wait()?

To recheck the condition after waking, because of spurious wakeups or other threads changing the state.

---

## What are the different ways to create a thread in Java, and how do Runnable and Callable differ?

Answer: There are four common approaches:

- Extend the Thread class.
- Implement Runnable and pass it to a Thread.
- Implement Callable and submit it to an ExecutorService.
- Use CompletableFuture, or virtual threads in Java 21+.

Implementing Runnable is preferred over extending Thread. Java has single inheritance, so extending Thread uses up your one superclass, and it also mixes the task with the mechanism that runs it.

The key differences between the two interfaces:

- `Runnable.run()` returns nothing and cannot throw checked exceptions.
- `Callable.call()` returns a value and can throw checked exceptions.
- A Callable is typically submitted to an executor, which returns a Future.

### What happens if you call `run()` instead of `start()`?

- The code runs on the current thread like a normal method call, so no new thread is created. Calling start() twice throws `IllegalThreadStateException`.

### What are the thread states?

- There are six: `NEW`, `RUNNABLE`, `BLOCKED` (waiting for a monitor lock), `WAITING` (from wait(), join() or park()), `TIMED_WAITING` (from sleep(ms) or wait(ms)), and `TERMINATED`.

### What are virtual threads? They arrived in Java 21.

- They are **_lightweight threads managed by the JVM rather than the OS_**, so you can run millions of them. They suit blocking I/O workloads well but offer no benefit for CPU-bound work.

---

## What is the difference between synchronized and ReentrantLock?

Answer: Both provide mutual exclusion and are reentrant, meaning the same thread can acquire the lock again without blocking itself.

synchronized is a language keyword. The lock is released automatically when the block exits, even if an exception is thrown, which makes it simpler and safer.

ReentrantLock is an explicit API with extra features:

- tryLock(), optionally with a timeout.
- lockInterruptibly(), which lets a waiting thread respond to interruption.
- A fairness policy.
- Multiple Condition objects per lock.

The trade-off is that you must release it yourself in a finally block.

Use synchronized by default. Reach for ReentrantLock when you need timeouts, interruptibility, fairness, or multiple conditions.

### What does a fair lock mean, and why isn’t it the default?

A fair lock grants access in roughly the order threads requested it. It isn’t the default because it lowers throughput.

### What is ReadWriteLock?

It allows many readers at once but only one writer. It’s useful for read-heavy data.

---

## What does `volatile` do? Is it enough to make `count++` thread-safe?

`Visibility`. A write by one thread is immediately visible to other threads, with no stale cached value.

It does not guarantee atomicity. count++ is actually three steps: read, increment, and write. Two threads can interleave those steps and lose an update. To fix this, use AtomicInteger or synchronization.

---

## Explain ThreadPoolExecutor and its parameters. Why avoid Executors.newFixedThreadPool() in production?

`ThreadPoolExecutor` reuses threads so you avoid the cost of creating a new thread for every task.

Its key parameters are:

- `corePoolSize`: threads kept alive even when idle.
- `maximumPoolSize`: the upper limit on threads.
- `keepAliveTime`: how long extra non-core threads may stay idle before being removed.
- `workQueue`: where tasks wait.
- `threadFactory`: controls naming and the daemon flag.
- `RejectedExecutionHandler`: what happens when the pool and queue are both full.

Tasks are handled in this order:

- If fewer than the core number of threads are running, create a new thread.
- Otherwise, add the task to the queue.
- If the queue is full, create threads up to the maximum.
- If even that limit is reached, reject the task.

The problem with `newFixedThreadPool` is that it uses an **_unbounded LinkedBlockingQueue_**, so a traffic spike can cause an OutOfMemoryError. newCachedThreadPool has a related risk: it can create unlimited threads. In production, build a `ThreadPoolExecutor` directly with a bounded queue and meaningful thread names.

---

## How do you identify deadlock in Java?

1. First, I would check whether the application is hanging or threads are stuck (check logs, API response).
2. I would generate a thread dump (list of each thread's state) using the jstack command: `jstack -l <PID>`.
3. I would search for the message `Found one Java-level deadlock`.
4. I would analyze which threads are waiting for locks and which threads are holding those locks.
5. If there is a circular dependency between threads, it indicates a deadlock.
