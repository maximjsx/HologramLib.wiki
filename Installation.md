# Installation

- Download HologramAPI-[version]**.jar** file from the [latest release](https://github.com/MaximFiedler/HologramAPI/releases)
- Upload the HologramAPI-[version]**.jar** file on your server (_yourserver/**plugins**_ folder)
- Add the plugin as a dependency to your plugin and use it

**Gradle installation**
```
repositories {
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.MaximFiedler:HologramAPI:1.1.1'
}
```
**Maven installation**
```
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>

<dependency>
  <groupId>com.github.MaximFiedler</groupId>
  <artifactId>HologramAPI</artifactId>
  <version>1.1.1</version>
</dependency>
```