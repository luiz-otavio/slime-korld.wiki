# Overview
We will look for how should we make a slime world, that's simple, but you need to ensure some conditions for that:
1. Creating a slime world depends on how the loader strategy works. As default, it'll save the compressed data in a dedicated file in the server path.
2. Compressing data from a slime world is a synchronous method, so it should be handled in a dedicated executor for not getting lag.

## Warning!
Those steps should happen after [registering the service in the services manager from Bukkit](https://github.com/luiz-otavio/slime-korld/wiki/Registering-the-service-in-Bukkit-services-manager), otherwise, it'll not work.

## Example
```java
// Load the slime korld service from Bukkit;
SlimeKorld slimeKorld = Bukkit.getServicesManager()
    .load(SlimeKorld.class);

// Use `SlimeWorldFactory#save` method to transform the world into compressed data.
Pair<SlimeWorld, byte[]> pair = slimeKorld.getFactory()
    .transform(player.getWorld());

// Use `SlimeLoaderStrategy` method to save the compressed data in a dedicated place. As default, it'll be in server path.
slimeKorld.getLoaderStrategy().save(pair.getKey(), pair.getValue());
```

If you have any questions, make an issue about that.
