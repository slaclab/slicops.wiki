**Asyncio**
Python framework for cooperative concurrency using coroutines and an event loop.

**Callback**
Function invoked automatically in response to an event such as a device update or monitor notification. 

**Concurrency**
Ability for multiple tasks to make progress during the same time period, even if not running simultaneously. 

**Consumer**
Task or thread that receives work items from a queue and processes them.

**Coroutine**
Function defined with `async def` that can suspend execution with `await` and resume later.

**Deadlock**
Situation where two or more tasks hold resources and wait indefinitely for each other to release them. 

**Event Loop**
Scheduler that runs coroutines and manages asynchronous execution in frameworks like asyncio.

**Generator**
Function that produces values lazily using `yield`, allowing incremental processing of data. 

**Mock IOC**
Simulated EPICS IOC used in tests to provide predictable PV values without real hardware. 

**Monitor**
Subscription mechanism that triggers callbacks when a PV value or connection state changes. 

**Parallelism**
Execution of tasks simultaneously on multiple CPU cores or machines to increase throughput. 

**Preemption**
Scheduling model where the system can interrupt a running task and switch execution to another task. 

**Producer**
Task or thread that generates work items and places them into a queue for processing.

**Producer–Consumer Pattern**
Concurrency design pattern where producers place work items in a queue and consumers process them asynchronously. 

**Queue**
Thread-safe or coroutine-safe structure used to pass work items between concurrent tasks.

**Thread**
Independent path of execution within a process that can run concurrently with other threads.

**Worker Thread**
Dedicated thread that processes queued work items sequentially to avoid blocking other parts of the system. 
