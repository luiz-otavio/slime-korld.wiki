# Overview
Loading a slime world is pretty simple, but you should ensure some issues which are thrown from loading worlds, such as: `InternalSlimeException`.

## Warning!
The follow steps should be handled after [registering the slime korld in the Bukkit services](https://github.com/luiz-otavio/slime-korld/wiki/Registering-the-service-in-Bukkit-services-manager).

## Example
```java
public class SlimePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        // Maybe you want to create the instance instead of loading it.
        SlimeKorld slimeKorld = Bukkit.getServicesManager()
            .load(SlimeKorld.class);

        World world = null;

        boolean exists;
        try {
            // Please, include the correct version of world.
            SlimeWorld slimeData = slimeKorld.getFactory()
                .createWorld("world-slime-test", WorldVersion.V1_8_R3);

            world = slimeData.initialize();

            exists = true;

            Bukkit.getLogger().info("World found");
        } catch (Exception exception) {
            exists = false;
        }
    }
}