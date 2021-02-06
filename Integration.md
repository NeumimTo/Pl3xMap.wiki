## Maven

```xml
<repository>
    <id>pl3x-repo</id>
    <url>https://repo.pl3x.net/</url>
</repository>
```
```xml
<dependency>
    <groupId>net.pl3x.map</groupId>
    <artifactId>pl3xmap-api</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

## Gradle

```kotlin
repositories {
    maven("https://repo.pl3x.net/")
}
```
```kotlin
dependencies {
    compileOnly("net.pl3x.map", "pl3xmap-api", "1.0.0-SNAPSHOT")
}
```
