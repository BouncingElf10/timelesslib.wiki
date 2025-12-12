# Countdowns & Cooldowns

TimelessLib provides a managers for countdowns (general timers) and cooldowns (owner–key scoped timers).
Both are built around the `CountdownManager` class, which automatically schedules ticks, dispatches callbacks on the main thread, and handles pausing, thresholds, intervals, and display helpers.

# Countdown Managers

A countdown manager manages all active countdowns.
They are obtained via TimelessLib:

```java
TimelessLib.getServerCountdownManager()
TimelessLibClient.getClientCountdownManager()
```

## Starting Countdowns

A countdown is started through a countdown manager:

```java
Countdown countdown = manager.start(Duration.ofSeconds(5));
```

This uses:

* tick interval: 50ms
* time source: `TimeSources.GAME_TIME`

### Other variants

```java
manager.startRealtime(totalDuration)                   // Uses REAL_TIME
manager.start(total, tickInterval, timeSource)         // Fully custom
```

Example:

```java
Countdown cd = manager.start(
        Duration.ofSeconds(10),
        Duration.ofMillis(20),
        TimeSources.REAL_TIME
);
```

Check the `CountdownManager` class for all available methods.

# Client Countdowns

`ClientCountdownManager` returns a wrapped `ClientCountdown` with typed callback helpers:

```java
TimelessLibClient.getClientCountdownManager()
    .startClient(Duration.ofSeconds(3))
        .onTick((client, remaining) -> { ... })
        .onFinish(client -> { ... })
        .displayToUser(); // Displays to the current client
```

These behave identically to normal countdowns but provide simplified callback types and UI helpers.

## Countdown Callbacks

A countdown supports four major callback types:

### Tick Callback

Runs every tick (based on the countdown’s tick interval):

```java
.onTick((ctx, remaining) -> { ... })
```

### Finish Callback

Runs once when the countdown reaches zero:

```java
.onFinish(ctx -> { ... })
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
```

## Display Helpers

TimelessLib provides built-in helpers to show countdowns to users.

### Server-side

```java
countdown.displayToUser(player);
countdown.displayNearbyUsers(position, radius);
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

A cooldown manager extends the countdown system by associating timers with an owner UUID and a string key.

There are two variants:

| Manager Type              | Description                                |
| ------------------------- | ------------------------------------------ |
| `ClientCooldownManager`   | Tracks cooldowns only for the local client |
| `ServerCooldownManager`   | Tracks cooldowns for arbitrary players     |

## Starting Cooldowns

A cooldown is simply a countdown indexed by `(owner, key)`.

Server:

```java
serverCooldownManager.start(playerUUID, "dash", Duration.ofSeconds(3));
```

Client:

```java
clientCooldownManager.start("dash", Duration.ofSeconds(3));
```

### Realtime Variant

```java
startRealtime(owner, key, duration);
```

### Only start if not active

```java
startIfAbsent(owner, key, duration, timeSource);
```

## Checking Cooldowns

```java
cooldownManager.isReady(owner, "ability")   // true if finished
cooldownManager.remaining(owner, "ability") // remaining time
```

Client variant:

```java
clientCooldownManager.isReady("dash");
clientCooldownManager.remaining("dash");
```

## Resetting Cooldowns

```java
cooldownManager.reset(owner, key);
cooldownManager.resetAll(owner);
```

Client variant:

```java
clientCooldownManager.reset("dash");
clientCooldownManager.resetAll();
```
Although I do not recommend ever using `resetAll()`

# Example

As a general practice, you can store your managers statically and start countdowns/cooldowns where needed.

```java
private static final CountdownManager<Minecraft> MANAGER = TimelessLibClient.getClientCountdownManager();

public static void startExample() {
    MANAGER.start(Duration.ofSeconds(5))
            .onTick((client, remaining) -> System.out.println("Remaining: " + remaining))
            .onThreshold(Duration.ofSeconds(2), client -> System.out.println("Hit threshold!"))
            .onFinish(client -> System.out.println("Finished!"));
}
```

Example cooldown:

```java
serverCooldownManager.start(player.UUID, "ability_cooldown", Duration.ofSeconds(10))
        .onFinish(server -> System.out.println("Cooldown ready!"));
```