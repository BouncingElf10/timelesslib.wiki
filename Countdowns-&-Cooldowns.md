# Countdowns & Cooldowns

TimelessLib provides managers for countdowns (general timers) and cooldowns (owner–key scoped timers).
Countdowns run their callbacks on the main thread, and you can pause them or show them to players. Cooldowns use a countdown underneath but only have what a cooldown needs, like checking if it's ready and how much time is left.

# Countdown Managers

A countdown manager manages all active countdowns.
They are obtained via TimelessLib:

```java
TimelessLib.countdowns()
TimelessLibClient.countdowns()
```

## Starting Countdowns

A countdown is started through a countdown manager:

```java
ServerCountdown countdown = TimelessLib.countdowns().start(Duration.ofSeconds(5));
```

This uses:

* tick interval: 50ms on the server, 10ms on the client
* time source: `TimeSources.GAME_TIME`

### Other variants

```java
manager.startRealtime(totalDuration)                   // Uses REAL_TIME
manager.start(total, tickInterval, timeSource)         // Fully custom
```

Example:

```java
ClientCountdown cd = TimelessLibClient.countdowns().start(
        Duration.ofSeconds(10),
        Duration.ofMillis(20),
        TimeSources.REAL_TIME
);
```

Check the `ServerCountdownManager` or `ClientCountdownManager` class for all available methods.

# Client & Server Countdowns

`ClientCountdownManager` returns a `ClientCountdown` and `ServerCountdownManager` returns a `ServerCountdown`:

```java
TimelessLibClient.countdowns()
    .start(Duration.ofSeconds(3))
        .onTick((client, remaining) -> { ... })
        .onFinish(client -> { ... })
        .displayToUser(); // Displays to the current client
```

Both work the same way. The callbacks get the client or the server depending on which one you use, and each has its own display helpers.

## Countdown Callbacks

A countdown supports four major callback types:

### Tick Callback

Runs every tick (based on the countdown’s tick interval):

```java
.onTick((ctx, remaining) -> { ... })
.onTick(remaining -> { ... }) // If you don't need the context
```

### Finish Callback

Runs once when the countdown reaches zero:

```java
.onFinish(ctx -> { ... })
.onFinish(() -> { ... }) // If you don't need the context
```

### Threshold Callback

Runs when a remaining-time threshold is crossed:

```java
.onThreshold(Duration.ofSeconds(5), ctx -> { ... })
```

### Interval Callback

Runs at fixed elapsed-time intervals independent of tick interval:

```java
.every(Duration.ofSeconds(1), ctx -> { ... })
```

## Pausing & Control

Countdowns support pausing, resuming, and cancellation:

```java
countdown.pause();
countdown.resume();
countdown.cancel();
countdown.pauseOrUnpause();
```

State queries:

```java
countdown.isPaused();
countdown.isCancelled();
countdown.isFinished();
countdown.remaining();
countdown.elapsed();
countdown.progress(); // 0.0 when it starts, 1.0 when it's done
```

## Finding Countdowns

```java
manager.get(countdown.id()); // Empty if it's no longer active
manager.activeCountdownCount();
manager.cancelAll();
```

I do not recommend using `cancelAll()`. Every mod shares the same manager, so it also cancels countdowns from other mods and the ones cooldowns run on.

## Display Helpers

TimelessLib provides built-in helpers to show countdowns to users.

### Server-side

```java
countdown.displayToUser(player);
countdown.displayNearbyUsers(position, radius); // Vec3, BlockPos, ServerPlayer or x, y, z
countdown.displayAllUsers();

countdown.displayToUser(player, timeFormat, prefix, suffix);
```

### Client-side

```java
clientCountdown.displayToUser();
clientCountdown.displayToUser(format, prefix, suffix);
```

These update every tick until the countdown ends.

# Cooldown Managers

A cooldown manager stores each cooldown under an owner UUID and an `Identifier` key. They are obtained via `TimelessLib.cooldowns()` and `TimelessLibClient.cooldowns()`.

There are two variants:

| Manager Type              | Description                                |
| ------------------------- | ------------------------------------------ |
| `ClientCooldownManager`   | Tracks cooldowns only for the local client |
| `ServerCooldownManager`   | Tracks cooldowns for arbitrary players     |

## The Easy Way

Most of the time you only need one if statement. Check if the cooldown is ready, then start it and do your thing:

```java
private static final Identifier DASH = Identifier.fromNamespaceAndPath("mymod", "dash");

public static void tryDash(ServerPlayer player) {
    if (TimelessLib.cooldowns().isReady(player.getUUID(), DASH)) {
        TimelessLib.cooldowns().start(player.getUUID(), DASH, Duration.ofSeconds(3));
        // Your ability goes here
    }
}
```

A cooldown that was never started counts as ready, so there is nothing to set up first. On the client it's the same with `TimelessLibClient.cooldowns()` and no UUID.

## Starting Cooldowns

Starting a cooldown returns a `Cooldown`. The examples below use the same `DASH` key.

Server:

```java
TimelessLib.cooldowns().start(player.getUUID(), DASH, Duration.ofSeconds(3));
```

Client:

```java
TimelessLibClient.cooldowns().start(DASH, Duration.ofSeconds(3));
```

If that key is already on cooldown, the old one is reset and a new one starts.

### Realtime Variant

```java
startRealtime(owner, key, duration);
```

### Only start if not active

```java
if (cooldownManager.isReady(owner, key)) {
    cooldownManager.start(owner, key, duration);
}
```

There is also a `startIfAbsent(owner, key, duration, timeSource)`, but in 2.0.0 and 2.0.1 it throws an `IllegalStateException` when the cooldown isn't active yet, so use the check above.

## The Cooldown Object

```java
Cooldown cooldown = cooldownManager.start(owner, key, duration);

cooldown.isReady();
cooldown.remaining();
cooldown.progress(); // 0.0 when it starts, 1.0 when it's ready
cooldown.reset();
cooldown.onReady(() -> { ... });
```

`onReady` also runs when the cooldown is reset early, including when you start the same key again.

## Checking Cooldowns

```java
cooldownManager.isReady(owner, key);   // true if finished or never started
cooldownManager.remaining(owner, key); // remaining time
```

Client variant:

```java
clientCooldownManager.isReady(DASH);
clientCooldownManager.remaining(DASH);
```

## Resetting Cooldowns

```java
cooldownManager.reset(owner, key);
cooldownManager.resetAll(owner);
```

Client variant:

```java
clientCooldownManager.reset(DASH);
clientCooldownManager.resetAll();
```
Although I do not recommend ever using `resetAll()`

# Example

As a general practice, you can store your client managers statically and start countdowns/cooldowns where needed.

```java
private static final ClientCountdownManager MANAGER = TimelessLibClient.countdowns();

public static void startExample() {
    MANAGER.start(Duration.ofSeconds(5))
            .onTick((client, remaining) -> System.out.println("Remaining: " + remaining))
            .onThreshold(Duration.ofSeconds(2), client -> System.out.println("Hit threshold!"))
            .onFinish(client -> System.out.println("Finished!"));
}
```

Example cooldown:

```java
TimelessLib.cooldowns().start(player.getUUID(), DASH, Duration.ofSeconds(10))
        .onReady(() -> System.out.println("Cooldown ready!"));
```