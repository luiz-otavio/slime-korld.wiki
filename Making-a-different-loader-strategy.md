# Overview
Saving/loading your slime world is something customizable, which is so powerful for environments with SQL/NoSQL databases or anything like that.

## Warning!
The follow steps should be handled after [registering the slime korld in the Bukkit services](https://github.com/luiz-otavio/slime-korld/wiki/Registering-the-service-in-Bukkit-services-manager).

## Example
```java
/**
 * @author Luiz Otávio de Farias Corrêa
 * @since 12/10/2022
 */
public class MySQLLoaderStrategy implements SlimeLoaderStrategy {

    private final Plugin plugin;

    public MySQLLoaderStrategy(Plugin plugin) {
        this.plugin = plugin;
    }

    @Override
    public Plugin getPlugin() {
        return plugin;
    }

    @Override
    public byte[] load(String name, boolean force) throws InternalSlimeException {
        // Loading the data from the database
        try (ResultSet resultSet = ...) {
            byte[] data = resultSet.getBytes("slime_data");

            if (data == null && force) {
                throw new InternalSlimeException("Slime data is null");
            }

            return data == null ? new byte[0] : data;
        } catch (Exception exception) {
            throw new InternalSlimeException("Failed to load slime data", exception);
        }
    }

    @Override
    public void save(SlimeWorld slimeWorld, byte[] data) throws InternalSlimeException {
        // Saving it to the database
        try (ResultSet resultSet = ...) {
            resultSet.updateBytes("slime_data", data);
        } catch (Exception exception) {
            throw new InternalSlimeException("Failed to save slime data", exception);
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

        slimeKorld.setLoaderStrategy(new MySQLLoaderStrategy(this));
    }
```