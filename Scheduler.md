# Scheduler

The Scheduler is TimelessLib’s general-purpose background task system.
It provides precise delayed execution, repeating tasks, pause/resume support, immediate execution triggers, and per-task IDs, all made by a high performance `ScheduledThreadPoolExecutor`.

Unlike the Countdown System, the Scheduler does **not** provide `GAME_TIME` or tick-based timing.
If you need game-time–synchronized timers, use `Countdown`s instead.
Use the Scheduler only for real-time multithreaded tasks.

# Overview

A scheduler manages asynchronous timed tasks.
Schedulers may be obtained via:

```java
TimelessLib.getServerScheduler()
TimelessLibClient.getClientScheduler()
```

Or created manually:

```java
Scheduler<MyContext> scheduler = new Scheduler<>(MyContext::instance);
```

Each scheduler requires:

* A context provider (supplied to task consumers)
* Optional configuration via `Scheduler.Config`
* An optional `ErrorHandler` for handling task exceptions

# Scheduler Configuration

`Scheduler.Config` controls thread count, thread factory, daemon settings, and error handling.

```java
Scheduler.Config config = new Scheduler.Config();
config.poolSize = 4;
config.daemonThreads = true;
config.errorHandler = (id, t) -> t.printStackTrace();

Scheduler<MyContext> scheduler = new Scheduler<>(MyContext::instance, config);
```

### Fields

| Field           | Description                                   |
| --------------- | --------------------------------------------- |
| `poolSize`      | Number of worker threads (default: CPU count) |
| `threadFactory` | Factory for creating worker threads           |
| `daemonThreads` | Whether threads run as daemons                |
| `errorHandler`  | Called when a scheduled task throws           |

# Scheduling Tasks

The scheduler supports three primary scheduling modes:

## Run After (Delayed Tasks)

Runs once after a delay:

```java
scheduler.after(Duration.ofSeconds(3), ctx -> {
    System.out.println("Task executed after 3 seconds!");
});
```

With a custom ID:

```java
scheduler.after("init_task", Duration.ofMillis(150), ctx -> { ... });
```

IDs must be unique and duplicates throw an exception.

## Run Repeating Tasks

### Fixed Delay (`every`)

Runs period after the previous execution **finishes**.

```java
scheduler.every(Duration.ofSeconds(1), ctx -> {
    System.out.println("Runs every 1 second, based on completion time!");
});
```

### Fixed Rate (`everyFixedRate`)

Runs at a consistent time interval, regardless of execution duration.

```java
scheduler.everyFixedRate(Duration.ofMillis(100), ctx -> {
    System.out.println("Runs exactly every 100ms at fixed rate.");
});
```

## Async Future Variant

Useful when you need a callback on task completion:

```java
CompletableFuture<Void> future =
    scheduler.afterAsync(Duration.ofSeconds(2), ctx -> {
        System.out.println("Finished!");
    });

future.thenRun(() -> System.out.println("Complete!"));
```

# TaskHandle

Every scheduled task returns a `TaskHandle` that can control the task at runtime.

```java
TaskHandle handle = scheduler.every(Duration.ofSeconds(1), ctx -> { ... });
```

### Cancelling

```java
handle.cancel();
```

### Pausing & Resuming

```java
handle.pause();
handle.resume();
handle.pauseOrUnpause();
```

Pausing will freeze the countdown until resumed.

# Runtime Status

```java
handle.isCancelled();
handle.isPaused();
handle.isRunning();
handle.isScheduled();
```

# Querying Timing Information

### Remaining delay

```java
handle.getRemainingDelay().ifPresent(d -> {
    System.out.println("Remaining: " + d);
});
```

### Period (repeating tasks)

```java
handle.getPeriod().ifPresent(System.out::println);
```

# Immediate Execution

The task can be triggered early:

```java
handle.runNow();
```

This does not affect the next scheduled run.

# Identifiers

Each task has a unique string ID:

```java
String id = handle.id();
```

You may assign IDs manually or let the scheduler generate random ones.

# Shutdown (Manual Schedulers Only)

If the scheduler is from TimelessLib (`getServerScheduler` / client variant), **never shut it down**.

For manual schedulers:

```java
scheduler.shutdown();
```

Or graceful shutdown:

```java
scheduler.shutdownGracefully(3, TimeUnit.SECONDS);
```

# Error Handling

Errors in tasks do **not** crash the scheduler.
Instead, they are forwarded to the configured `ErrorHandler`:

```java
config.errorHandler = (taskId, throwable) -> {
    System.err.println("Task failed: " + taskId);
    throwable.printStackTrace();
};
```

Default: no-op.

# Example

```java
Scheduler<MinecraftServer> scheduler = TimelessLib.getServerScheduler();

// Run after 1 second
scheduler.after(Duration.ofSeconds(1), server ->
        System.out.println("Hello!")
);

// Repeating every 500ms, fixed rate
TaskHandle repeating = scheduler.everyFixedRate(Duration.ofMillis(500), server ->
        System.out.println("Tick!")
);

// Pause after 3 seconds
scheduler.after(Duration.ofSeconds(3), server ->
        repeating.pause()
);

// Resume after 5 seconds
scheduler.after(Duration.ofSeconds(5), server ->
        repeating.resume()
);
```