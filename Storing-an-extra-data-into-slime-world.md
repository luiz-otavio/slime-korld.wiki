# Overview
An income feature of `slime-korld` is the way to save extra data into the slime world. When it's come to save chests types, mini-game configs and more, it'll be useful alot!

## Warning!
The follow steps should be handled after [registering the slime korld in the Bukkit services](https://github.com/luiz-otavio/slime-korld/wiki/Registering-the-service-in-Bukkit-services-manager).

## Example
```java
/**
 * @author Luiz Otávio de Farias Corrêa
 * @since 12/10/2022
 */
public class SlimeAbstractDataImpl extends AbstractSlimeData {
    public SlimeAbstractDataImpl(Plugin plugin) {
        super(plugin, "my_slime_data");
    }

    @Override
    public void serialize(SlimeWorld slimeWorld, SlimePersistentContainer persistentContainer) {
        // Saving the data to the container
        persistentContainer.set(SlimeDataType.STRING, "my_string", "Hello World!");
    }

    @Override
    public void deserialize(SlimeWorld slimeWorld, SlimePersistentContainer persistentContainer) {
        // Loading the data
        String myString = persistentContainer.get(SlimeDataType.STRING, "my_string");

        if (myString != null) {
            System.out.println("My string is: " + myString);
        }
    }
}
```

In your plugin class:
```java
    @Override
    public void onEnable() {
        // Maybe you want to create the instance instead of loading it.
        SlimeKorld slimeKorld = Bukkit.getServicesManager()
            .load(SlimeKorld.class);

        slimeKorld.getDataRegistry().registerOne(new SlimeAbstractDataImpl(this));
    }
```