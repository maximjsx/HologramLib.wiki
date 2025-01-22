## Prerequisites

HologramLib requires:
- [PacketEvents](https://www.spigotmc.org/resources/80279/) installed on your server
- Minecraft version 1.19.4 or higher

## Server Installation

1. Download the following files:
   - `HologramLib-[version].jar` from the [latest release](https://github.com/max1mde/HologramLib/releases)
   - `packetevents-[version].jar` from [SpigotMC](https://www.spigotmc.org/resources/80279/)

2. Place both jar files in your server's `plugins` folder

## Adding as Dependency

### Gradle

Add to your `build.gradle`:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.max1mde:HologramLib:1.6.7'
}
```

<details> <summary>Click to expand Kotlin DSL version</summary>

````kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.max1mde:HologramLib:1.6.7")
}
````

</details>

### Maven

Add to your `pom.xml`:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.max1mde</groupId>
    <artifactId>HologramLib</artifactId>
    <version>1.6.7</version>
    <scope>provided</scope>
</dependency>
```

## Plugin Configuration

Add HologramLib as a dependency in your `plugin.yml`:

```yaml
depend:
    - HologramLib
```

## PacketEvents Integration

If you plan to use features like `ItemStack` for item holograms, [you'll need to add PacketEvents as a compile-only dependency](https://github.com/retrooper/packetevents/wiki/Depending-on-pre%E2%80%90built-PacketEvents).


## Important Notes

- When using Shadow Jar, avoid using `minimize()` as it can break HologramLib functionality
- Always use the latest version of HologramLib for best compatibility and features
- Keep PacketEvents updated

## Verification

To verify your installation:

1. Start your server
2. Check the console for any HologramLib startup messages
3. Verify that both HologramLib and PacketEvents are listed in the plugins list (`/plugins`)

If you encounter any issues during installation, join our [Discord server](https://discord.gg/2UTkYj26B4) for support.