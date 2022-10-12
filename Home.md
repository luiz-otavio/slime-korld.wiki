# Overview
Slime Korld is a library that allows you to create Slime Worlds in a Minecraft Server.
It introduce the right format of the slime format with extra data features and a simple API.

Even it's simple, you can customize some delegates to change the way the world is generated or it's stored.

# Installing
Please, follow the snippets for your dedicated build-tool:

### Gradle
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation('me.luizotavio.minecraft:slime-korld:${LATEST_VERSION}'
}
```

### Gradle DSL
```kt
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("me.luizotavio.minecraft:slime-korld:${LATEST_VERSION}")
}
```

### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>me.luizotavio.minecraft</groupId>
        <artifactId>slime-korld</artifactId>
        <version>${LATEST_VERSION}</version>
    </dependency>
</dependencies>
```

If you have more snippets to include in, make a pull request!
## Next Steps
Please follow those tutorials if you have any questions:
* [Registering the service in Bukkit services manager](https://github.com/luiz-otavio/slime-korld/wiki/Registering-the-service-in-Bukkit-services-manager);
* [Creating a slime world](https://github.com/luiz-otavio/slime-korld/wiki/Creating-a-slime-world);
* [Loading a slime world](https://github.com/luiz-otavio/slime-korld/wiki/Loading-a-slime-world);
* [Storing an extra data into slime world](https://github.com/luiz-otavio/slime-korld/wiki/Storing-an-extra-data-into-slime-world);
* [Making a different loader strategy](https://github.com/luiz-otavio/slime-korld/wiki/Making-a-different-loader-strategy).

