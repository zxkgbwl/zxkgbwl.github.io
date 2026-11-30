# Understanding Callbacks and Asynchronous Execution in Java

## 1. The basic idea: callback and asynchronous execution

Imagine ordering a burger at In-N-Out. The staff gives you an order number and continues preparing your food. You do not need to wait at the counter. When the order is ready, they call your number so you know when to pick it up.

This is an example of asynchronous work: you place an order, continue doing something else, and receive the result later.

### Code

```java
public class AsyncDemo {

    public static void main(String[] args) {

        System.out.println("main thread: order");

        doAsyncTask(a -> {
            System.out.println("get result: " + a);
        });

        System.out.println("main thread: continue to work");
    }

    static void doAsyncTask(java.util.function.Consumer<String> callback) {

        System.out.println("doAsyncTask: begin");

        new Thread(() -> {
            System.out.println(Thread.currentThread().getName() + ": begin");

            // Simulate a time-consuming task
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }

            String result = "burger is done";

            // After the task is done, invoke the callback function
            callback.accept(result);

            System.out.println(Thread.currentThread().getName() + ": end");

        }).start();

        System.out.println("doAsyncTask: end");
    }
}
```

### Output

```text
main thread: order
doAsyncTask: begin
doAsyncTask: end
main thread: continue to work
Thread-0: begin
get result: burger is done
Thread-0: end
```

> The exact interleaving of messages from different threads can vary. The output above is one possible execution.

## 2. What does `doAsyncTask()` do?

It passes the lambda object to the `callback` parameter, creates and starts a new thread, and then returns.

Therefore, `doAsyncTask()` is not itself a special asynchronous function. It is an ordinary Java method that starts work on another thread.

The following lambda:

```java
a -> {
    System.out.println("get result: " + a);
}
```

is compatible with `Consumer<String>`.

Conceptually, the lambda is represented by an object whose reference is held by the `callback` parameter. The new thread's task captures that callback reference. As a result, even after `doAsyncTask()` returns, the callback can still be accessed by the new thread.

When the task finishes, it calls:

```java
callback.accept(result);
```

The callback receives `result` as its argument and executes the print statement.

After the thread finishes and there are no remaining references to the callback, the callback object may become eligible for garbage collection. The JVM decides when to actually reclaim it.

## 3. What happens when there are many requests?

Now imagine a Starbucks with 50 customers. When each customer orders coffee, the staff records the customer's name and starts preparing the order. When a coffee is ready, the staff calls the corresponding customer's name.

Assume all 50 customers have different names. In the program below, a request ID plays the role of each customer's name.

### Code

```java
public class AsyncManager {

    // Generate unique IDs
    private final AtomicLong idGenerator = new AtomicLong(100);

    // Store the relationship between request IDs and callbacks
    private final Map<Long, Consumer<String>> callbacks =
            new ConcurrentHashMap<>();

    // Working thread pool: the Starbucks staff
    private final ExecutorService executor =
            Executors.newFixedThreadPool(5);

    // Submit an asynchronous task, like placing a coffee order
    public long submit(Consumer<String> callback) {

        // 1. Generate a request ID
        long requestId = idGenerator.incrementAndGet();

        // 2. Save the request ID and callback in the map
        callbacks.put(requestId, callback);

        // 3. Submit the asynchronous task: start making the coffee
        executor.submit(() -> {

            try {
                // It takes around 1,000–3,000 ms to make a coffee
                Thread.sleep(
                        ThreadLocalRandom.current()
                                .nextInt(1000, 3000)
                );

                // Message for the customer
                String result =
                        "The coffee for " + requestId + " is completed";

                // 4. Find the customer and remove the callback
                //    from the pending list
                Consumer<String> handler = callbacks.remove(requestId);

                // 5. Notify the customer
                if (handler != null) {
                    handler.accept(result);
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        return requestId;
    }

    public void shutdown() {
        System.out.println("Stop receiving new orders");
        executor.shutdown();
    }

    public int pendingCount() {
        return callbacks.size();
    }

    public static void main(String[] args) throws Exception {

        AsyncManager manager = new AsyncManager();

        System.out.println("Starbucks is open!");

        // Simulate 50 people placing orders
        for (int i = 0; i < 50; i++) {

            long id = manager.submit(result -> {
                System.out.println(
                        Thread.currentThread().getName()
                                + " Notice: " + result
                );
            });
        }

        System.out.println("50 orders have been submitted");

        // Stop accepting new orders
        manager.shutdown();

        // Wait for the submitted tasks to finish
        manager.executor.awaitTermination(1, TimeUnit.MINUTES);

        System.out.println("Pending callbacks: " + manager.pendingCount());
    }
}
```

### Output

```text
Starbucks is open!
50 orders have been submitted
Stop receiving new orders
pool-1-thread-4 Notice: The coffee for 104 is completed
pool-1-thread-2 Notice: The coffee for 102 is completed
pool-1-thread-1 Notice: The coffee for 101 is completed
pool-1-thread-5 Notice: The coffee for 105 is completed
pool-1-thread-3 Notice: The coffee for 103 is completed
pool-1-thread-4 Notice: The coffee for 106 is completed
pool-1-thread-2 Notice: The coffee for 107 is completed
pool-1-thread-3 Notice: The coffee for 110 is completed
pool-1-thread-1 Notice: The coffee for 108 is completed
pool-1-thread-5 Notice: The coffee for 109 is completed
pool-1-thread-2 Notice: The coffee for 112 is completed
pool-1-thread-1 Notice: The coffee for 114 is completed
pool-1-thread-5 Notice: The coffee for 115 is completed
pool-1-thread-4 Notice: The coffee for 111 is completed
pool-1-thread-3 Notice: The coffee for 113 is completed
pool-1-thread-1 Notice: The coffee for 117 is completed
pool-1-thread-2 Notice: The coffee for 116 is completed
pool-1-thread-4 Notice: The coffee for 119 is completed
pool-1-thread-3 Notice: The coffee for 120 is completed
pool-1-thread-5 Notice: The coffee for 118 is completed
pool-1-thread-4 Notice: The coffee for 123 is completed
pool-1-thread-1 Notice: The coffee for 121 is completed
pool-1-thread-2 Notice: The coffee for 122 is completed
pool-1-thread-5 Notice: The coffee for 125 is completed
pool-1-thread-3 Notice: The coffee for 124 is completed
pool-1-thread-2 Notice: The coffee for 128 is completed
pool-1-thread-5 Notice: The coffee for 129 is completed
pool-1-thread-4 Notice: The coffee for 126 is completed
pool-1-thread-3 Notice: The coffee for 130 is completed
pool-1-thread-1 Notice: The coffee for 127 is completed
pool-1-thread-2 Notice: The coffee for 131 is completed
pool-1-thread-5 Notice: The coffee for 132 is completed
pool-1-thread-2 Notice: The coffee for 136 is completed
pool-1-thread-4 Notice: The coffee for 133 is completed
pool-1-thread-3 Notice: The coffee for 134 is completed
pool-1-thread-1 Notice: The coffee for 135 is completed
pool-1-thread-4 Notice: The coffee for 139 is completed
pool-1-thread-5 Notice: The coffee for 137 is completed
pool-1-thread-2 Notice: The coffee for 138 is completed
pool-1-thread-1 Notice: The coffee for 141 is completed
pool-1-thread-3 Notice: The coffee for 140 is completed
pool-1-thread-2 Notice: The coffee for 144 is completed
pool-1-thread-3 Notice: The coffee for 146 is completed
pool-1-thread-4 Notice: The coffee for 142 is completed
pool-1-thread-5 Notice: The coffee for 143 is completed
pool-1-thread-1 Notice: The coffee for 145 is completed
pool-1-thread-3 Notice: The coffee for 148 is completed
pool-1-thread-2 Notice: The coffee for 147 is completed
pool-1-thread-4 Notice: The coffee for 149 is completed
pool-1-thread-5 Notice: The coffee for 150 is completed
Pending callbacks: 0
```

> The completion order is not guaranteed. Different worker threads finish their tasks at different times, so the request IDs appear out of order.

## 4. How does the 50-request example work?

The `main` method creates one `AsyncManager` and submits 50 lambda callbacks. Each submission:

1. Generates a unique request ID.
2. Stores the relationship between that ID and its callback in the map.
3. Submits a task to the thread pool.
4. When the task finishes, looks up the callback using the request ID.
5. Removes the callback from the map and invokes it.

The thread pool has 5 worker threads. This means up to 5 tasks can execute concurrently; the remaining tasks wait in the executor's queue.

The main thread does not wait for each coffee to be prepared. It submits the tasks, requests executor shutdown (which still allows already-submitted tasks to finish), and then waits for termination.

When all tasks have completed successfully, the callbacks have been removed from the map, so the pending callback count is `0`.

---

## Key takeaway

The callback principle is the same for one request or many requests: the program establishes a relationship between a task and the logic that should handle its result.

With many independent requests, request IDs and a thread-safe map provide one way to keep those relationships organized. A thread pool controls how many tasks execute concurrently; it does not need to create one thread for every request.
