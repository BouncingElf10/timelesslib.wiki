# Animation System

The animation system is built around `AnimationTimeline`s. A timeline contains one or more channels, each responsible for animating a single value (double or Vec3). All timelines are automatically updated by the library so no manual `.update(...)` calls are required.

# Timelines

A timeline is created through the client animation manager:

```java
TimelessLibClient.getClientAnimationManager().createTimeline(id)
// or
TimelessLib.getClientAnimationManager().createTimeline(id)
```

Example:

```java
private static final AnimationTimeline GUI_TIMELINE_GAMETIME =
        TimelessLibClient.getClientAnimationManager()
            .createTimeline("gui_gametime")
            .loop(true)
            .setTimeSource(TimeSources.GAME_TIME);
```

Check the `AnimationTimeline` class for all available methods.

# Channels

A timeline can contain many channels, each animating one data type:

```java
channelDouble("id")
channelVec3("id")
```

Example:

```java
GUI_TIMELINE_GAMETIME.channelDouble("linear_gametime")
        .keyframe(0, 0)
        .keyframe(5, 100)
        .keyframe(10, 0)
        .defaultEasing(Easing.LINEAR)
        .defaultInterpolation(Interpolation.EASE)
        .bind(value -> linearGametimeOffset = value);
```

Check the `ChannelDouble` or `ChannelVec3` class for all available methods.

# Keyframes

A keyframe is defined by a time (seconds) or a duration and a value:

```java
.keyframe(timeSeconds, value)
.keyframe(duration, value)
```

Example:

```java
.keyframe(0, 0)
.keyframe(5, 100)
.keyframe(Duration.ofSeconds(10), 0)
```
It can also optionally pass in a perkeyframe `Interpolation` or `Easing`
```java
.keyframe(0, 0, Easing.EASE_IN_OUT)
.keyframe(5, 100, Interpolation.CATMULL)
.keyframe(Duration.ofSeconds(10), 0, Interpolation.EASE, Easing.EASE_IN_BACK)
```

# Easing & Interpolation

Easing controls the speed curve.
Interpolation controls the path between values.

Examples you can use:

### Easing

* `Easing.LINEAR`
* `Easing.EASE_OUT_QUAD`
* `Easing.EASE_IN_OUT_SINE`

### Interpolation

* `Interpolation.STEP`
* `Interpolation.LINEAR`
* `Interpolation.EASE`
* `Interpolation.CATMULL`

Check the `Interpolation` or `Easing` class for all available enums. (all the easings taken from [easings.net](https://easings.net/))

# Easing / Interpolation Hierarchy

The system resolves easing and interpolation using this priority order:

1. **Keyframe-specific easing / interpolation**
2. **Channel default easing / interpolation**
3. **Timeline default easing / interpolation**

In other words:

> **Keyframes override Channels, Channels override Timelines.**
> If a level does not define easing/interpolation, it inherits from the level above it.

---

# Binding Output

Each channel should have a `.bind(...)` call:

```java
.bind(value -> yourVariable = value);
// or 
.bind(Class::setVariable);
```

This callback receives the per-frame interpolated value and allows you to apply it to your UI, entity state, effects, etc.

Examples:

```java
.bind(value -> DoubleValue = value);
.bind(value -> Vec3Value = value);
.bind(Balloon::setPosition);
```
# Example

As a general practice I always assign my timelines static-ly and add the channels in a static block

```java
private static double doubleOffset;
private static Vec3 vec3PositionOffset;

private static final AnimationTimeline TIMELINE_GAMETIME = TimelessLibClient.getClientAnimationManager()
            .createTimeline("gui_gametime")
            .loop(true)
            .setTimeSource(TimeSources.GAME_TIME);

static {
    TIMELINE_GAMETIME.channelDouble("channel_double")
            .keyframe(0,  0)
            .keyframe(5,  100)
            .defaultEasing(Easing.EASE_OUT_QUAD)
            .defaultInterpolation(Interpolation.EASE)
            .bind(value -> doubleOffset = value);

    TIMELINE_GAMETIME.channelVec3("channel_vec3")
            .keyframe(0, new Vec3(0, 0, 0))
            .keyframe(2, new Vec3(100, 0, 0))
            .keyframe(4, new Vec3(100, 50, 0))
            .keyframe(6, new Vec3(0, 50, 0))
            .keyframe(8, new Vec3(0, 0, 0))
            .defaultEasing(Easing.LINEAR)
            .defaultInterpolation(Interpolation.LINEAR)
            .bind(value -> vec3PositionOffset = value);
}

public static void play() {
    TIMELINE_GAMETIME.play();
}
```