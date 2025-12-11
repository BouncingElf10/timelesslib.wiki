Before we begin its important to understand two concepts of the library, the Client/Server distinction and Time Sources (Game Time/Real Time).

# Client vs. Server
TimelessLib's managers are split into two categories based on their environment.
## Client
These components are designed for client specific logic and are always available once the mod loads on the client side (TimelessLibClient). They are non-null and safe to access at any time. You can access all client functions in the lib through TimelessLibClient like `TimelessLibClient.getClientScheduler()`. Methods provided by Client managers, such as callbacks, pass the Minecraft client instance like `.onFinish(client -> { ... })`

## Server
These components are designed for server specific logic and are only available when the `MinecraftServer` is running (in a world). They are null otherwise and will throw an `IllegalStateException` if accessed too early or too late. You must check with `TimelessLib.isServerInitialized()` before attempting access. Methods provided by Server managers, such as callbacks, pass the `MinecraftServer` instance like `.onFinish(server-> { ... })`

# Time Source
This defines what clock a task or manager uses, primarily determining if it respects game pauses when the client is in singleplayer. You specify the time source (a `TimeSource` object) when setting up most utilities (Cooldowns, Countdowns, Animations) or with a premade method.
## `TimeSources.GAME_TIME`
The clock stops advancing when the client game is paused but only a single-player world. So if the client is paused on a dedicated server the time will **not** stop. Only when the world is paused the time will be paused.
## `TimeSources.REAL_TIME`
The clock never stops using System.nanoTime(). Will not respect any pauses.

# Getting Started
Now with your newfound knowledge you can access any of the Managers or util of this Lib
### TimelessLib
```java
public static MinecraftServer getServer()

public static Scheduler<MinecraftServer> getServerScheduler()

public static CountdownManager<MinecraftServer> getServerCountdownManager()

public static ServerCooldownManager<MinecraftServer> getServerCooldownManager()

public static AnimationManager getServerAnimationManager()
```
### TimelessLibClient
```java
public static Scheduler<Minecraft> getClientScheduler()

public static ClientCountdownManager<Minecraft> getClientCountdownManager()

public static ClientCooldownManager<Minecraft> getClientCooldownManager()

public static AnimationManager getClientAnimationManager()
```
### Utils
```java
TimeAnchor.createGameTime(); // Creates a gametime TimeAnchor
new TimeAnchor(TimeSources.REAL_TIME); // Another way to create an TimeAnchor

TimeConversions.convert(amount, from, to);
TimeFormatter.format(time, TimeFormat format);
TimeParser.parse("2h 4mins")
```
