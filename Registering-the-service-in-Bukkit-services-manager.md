# Overview
Registering is the main processing for using `slime-korld` library.

## Example
```java
public class SlimePlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        BukkitSlimeKorld.createInstance(this);

        Bukkit.getLogger().info("Plugin enabled");

        // Retrieve the slime korld with:
        Bukkit.getServicesManager().load(SlimeKorld.class);
    }
}
```

## Warning!
In some cases, it might will be already loaded from another plugin, but don't worry about it! You can look for where it's loading from and the current version of the service with `SlimeKorld#getVersion`.