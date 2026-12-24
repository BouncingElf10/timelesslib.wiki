# Scheduler

The Scheduler is TimelessLib’s general-purpose background task system.
It runs delayed tasks, repeating tasks and sequences of steps on a `ScheduledThreadPoolExecutor`. Every task has an ID, and you can pause it, resume it or run it early.

Unlike the Countdown System, the Scheduler does **not** provide `GAME_TIME` or tick-based timing.
If you need game-time–synchronized timers, use `Countdown`s instead.
Use the Scheduler only for real-time multithreaded tasks.

# Overview

A scheduler manages asynchronous timed tasks.
Schedulers may be obtained via:

```java
TimelessLib.scheduler()
TimelessLibClient.scheduler()
```

These are the only two, you can't create your own.

## Threads

Tasks don't run on the main thread. If a task changes the world or anything else in the game, wrap that part in `execute`:

```java
TimelessLib.scheduler().after(Duration.ofSeconds(3), server ->
        server.execute(() -> { ... })
);
```

# Scheduling Tasks

The scheduler supports three primary scheduling modes. They all pass the server or client to your task, and except for `afterAsync` you can also give them a `() -> { ... }` if you don't need it.

## Run After (Delayed Tasks)

Runs once after a delay:

```java
scheduler.after(Duration.ofSeconds(3), ctx -> {
    System.out.println("Task executed after 3 seconds!");
});
```

With a custom ID:

```java
scheduler.after(Identifier.fromNamespaceAndPath("mymod", "init_task"), Duration.ofMillis(150), ctx -> { ... });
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

# Sequences

A sequence runs steps one after another. Each delay starts when the previous step finishes:

```java
TaskHandle handle = scheduler.sequence()
        .then(Duration.ofSeconds(1), ctx -> System.out.println("3"))
        .then(Duration.ofSeconds(1), ctx -> System.out.println("2"))
        .then(Duration.ofSeconds(1), () -> System.out.println("1"))
        .start();
```

The `TaskHandle` controls the whole sequence, so cancelling it also cancels the steps that haven't run yet. You can give it an ID with `.start(id)`. If a step throws, the next one still runs.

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

This does not affect the next scheduled run, so a task made with `after` will run a second time when its delay is over. On a sequence it runs the current step early and moves on to the next one.

# Identifiers

Each task has a unique `Identifier`:

```java
Identifier id = handle.id();
```

You may assign IDs manually or let the scheduler generate random ones.

You can use the ID to find a task again:

```java
scheduler.get(id).ifPresent(TaskHandle::cancel); // Empty if it's no longer active
scheduler.activeTaskCount();
```

There is also `scheduler.cancelAll()`, but every mod shares the same scheduler so it cancels their tasks too.

# Shutdown

**Never** call `shutdown()` or `shutdownGracefully(...)`, it would stop the scheduler for every mod. The server scheduler is shut down for you when the server stops, which cancels its tasks.

# Error Handling

Errors in tasks do **not** crash the scheduler.
They are logged with the ID of the task. If you want to handle them yourself, use `afterAsync` and do it on the future:

```java
scheduler.afterAsync(Duration.ofSeconds(2), ctx -> { ... })
        .exceptionally(throwable -> {
            throwable.printStackTrace();
            return null;
        });
```

# Example

```java
ServerScheduler scheduler = TimelessLib.scheduler();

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