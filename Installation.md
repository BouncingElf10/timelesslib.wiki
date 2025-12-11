Installing TimelessLib is as easy as any other library

Add this to your `build.gradle` repositories block
```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}
```
And this to the dependencies block
```gradle
dependencies {
    modImplementation "maven.modrinth:timelesslib:${project.timelesslib_version}"
}
```
Then add the version to your `gradle.properties`
```
timelesslib_version=VERSION
```
You can check the for version in the table below or on the [Modrinth version page](https://modrinth.com/mod/timelesslib/versions)
| TimelessLib Version              | Minecraft Versions           | Loader |
| -------------------------------- | ---------------------------- | ------ |
| **1.0.16-fabric-1.20.5** | 1.21–1.21.10 / 1.20.5–1.20.6 | Fabric |
| **1.0.16-fabric-1.19.3-1.20.4**  | 1.20–1.20.4 / 1.19.3–1.19.4  | Fabric |
| **1.0.16-fabric-1.19-1.19.2**    | 1.19–1.19.2                  | Fabric |
| **1.0.16-fabric-1.17-1.18.2**    | 1.18.x / 1.17.x              | Fabric |
| **1.0.16-fabric-1.14-1.16.5**    | 1.16.x / 1.15.x / 1.14.x     | Fabric |

Now your read to start using TimelessLib!
