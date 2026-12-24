# Animation System

The animation system is built around `AnimationTimeline`s. A timeline contains one or more channels, each responsible for animating a single value (double or Vec3). All timelines are automatically updated by the library so no manual `.update(...)` calls are required.

# Timelines

A timeline is created through the client or server animation manager:

```java
TimelessLibClient.animations().createTimeline(id)
// or
TimelessLib.animations().createTimeline(id)
```

Creating a timeline with an ID that's already taken replaces the old one. If you want the old one back instead, use `getOrCreateTimeline(id)`.

Example:

```java
private static final AnimationTimeline GUI_TIMELINE_GAMETIME =
        TimelessLibClient.animations()
            .createTimeline(Identifier.fromNamespaceAndPath("mymod", "gui_gametime"))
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
.keyframe(0, 0, Easing.EASE_IN_OUT_SINE)
.keyframe(5, 100, Interpolation.CATMULL)
.keyframe(Duration.ofSeconds(10), 0, Easing.EASE_IN_BACK, Interpolation.EASE)
```
These apply from that keyframe until the next one.

# Easing & Interpolation

Easing controls the speed curve.
Interpolation controls the path between values.

Easings are only used by `Interpolation.EASE`, which is the default. The other interpolations ignore them.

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

Check the `Interpolation` or `Easing` class for all available options. (all the easings taken from [easings.net](https://easings.net/)) You can also make your own easing with `Easing.createBezier(x1, y1, x2, y2)`.

# Easing / Interpolation Hierarchy

The system resolves easing and interpolation using this priority order:

1. **Keyframe-specific easing / interpolation**
2. **Channel default easing / interpolation**
3. **Timeline default easing / interpolation**

In other words:

> **Keyframes override Channels, Channels override Timelines.**
> If a level does not define easing/interpolation, it inherits from the level above it.

Vec3 channels are the exception. They start with their own defaults (`Interpolation.EASE` and `Easing.LINEAR`), so the timeline defaults only reach double channels. Set the defaults on the Vec3 channel itself.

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
# Copying Timelines

You can set up one timeline and spawn copies of it:

```java
AnimationTimeline copy = TIMELINE.copy().randomiseId();
copy.channelDouble("channel_double").bind(value -> yourVariable = value);

TimelessLibClient.animations().addTimeline(copy);
copy.play();
```

`copy()` keeps the keyframes and settings but not the `.bind(...)` calls or the timeline callbacks, so add those again on the copy. Call `removeTimeline(copy.id())` once you're done with it.

# Example

As a general practice I always assign my client timelines static-ly and add the channels in a static block. This doesn't work for server timelines, make those after the server has started like in the non-static example below.

```java
private static double doubleOffset;
private static Vec3 vec3PositionOffset;

private static final AnimationTimeline TIMELINE_GAMETIME = TimelessLibClient.animations()
            .createTimeline(Identifier.fromNamespaceAndPath("mymod", "gui_gametime"))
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

## Non-static Example

If you need several of the same animation at once, give each object its own timeline. Every timeline needs a different ID, otherwise the new one replaces the old one.

```java
public class Popup {
    private final AnimationTimeline timeline;
    private double offset = -50;

    public Popup() {
        timeline = TimelessLibClient.animations()
                .createTimeline(Identifier.fromNamespaceAndPath("mymod", "popup-" + UUID.randomUUID()))
                .onFinish(this::remove);

        timeline.channelDouble("offset")
                .keyframe(0, -50, Easing.EASE_OUT_QUAD)
                .keyframe(0.5, 0)
                .bind(value -> offset = value);

        timeline.play();
    }

    public double getOffset() {
        return offset;
    }

    public void remove() {
        TimelessLibClient.animations().removeTimeline(timeline.id());
    }
}
```

The manager keeps every timeline until you remove it, so this one removes itself when it finishes. A looping timeline never finishes, so call `remove()` yourself when you're done with it. For the server, use `TimelessLib.animations()`.