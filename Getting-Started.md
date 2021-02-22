ItemAPI is easy to use in your own plugins. The following guide describes how to get started with ItemAPI. More advanced usage is included in this wiki on subsequent pages. For all tutorials, we'll assume that you're using Bukkit's YAML API. Configurate is also supported and code examples would be the same except that you would use `ConfigurateConfigSection` instead of `BukkitConfigSection`.

# Add ItemAPI as a Dependency

The first step is to add ItemAPI as a dependency in your project. Since this is a library, it must also be **shaded** into your project.

## Maven

Add the following repository:
```
<repository>
    <id>magicmq-repo</id>
    <url>https://repo.magicmq.dev/repository/maven-releases/</url>
</repository>
```
Then, add the following dependency:
```
<dependency>
    <groupId>dev.magicmq</groupId>
    <artifactId>itemapi</artifactId>
    <version>{VERSION}</version>
</dependency>
```
Replace `{VERSION}` with the latest version shown on the [releases](https://github.com/magicmq/ItemAPI/releases) page.

To shade ItemAPI into your plugin, use the `maven-shade-plugin`. Under the `plugins` section of the `build` section of your `pom.xml`, add the following:

```
<plugin>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.2.3</version>
    <executions>
        <execution>
            <id>shade</id>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <finalName>${project.name}-${project.version}</finalName>
    </configuration>
</plugin>
```

## Gradle

Add the following repository:
```
repositories {
    ...
    magicmq-repo { url 'https://repo.magicmq.dev/repository/maven-releases/' }
}
```
Then, add the following dependency:
```
dependencies {
    ...  
    compile 'dev.magicmq.itemapi:{VERSION}'
}
```
Replace `{VERSION}` with the latest version shown on the [releases](https://github.com/magicmq/ItemAPI/releases) page.

To shade ItemAPI into your plugin, use the [shadow](https://github.com/johnrengelman/shadow) plugin. Under the `plugins` section of your `build.gradle`, add the plugin:

```
plugins {
    ...
    id 'com.github.johnrengelman.shadow' version '5.0.0'
}
```

Next, add the following to the bottom of your `build.gradle`:

```
shadowJar {
    baseName = project.name
    version = project.version
}
```

Now, to build your project with ItemAPI shaded into the plugin, execute the `shadowJar` task.

# Loading a configuration file and parsing an item

Let's assume that the item we want to parse is located in your plugin's `config.yml` file. We will also assume that it is located in a config section called `test`. This is our item:

```
test:
  material: DIAMOND_SWORD
  amount: 1
  damage: 50
  name: '&c&lTest Sword'
  lore:
    - '&6This is a test.'
  enchantments:
    - 'SHARPNESS:4'
    - 'KNOCKBACK:2'
```

Because ItemAPI supports multiple configuration APIs, we'll need to use ItemAPI's configuration wrapper. Since it's assumed that you're using Bukkit's YAML API (and not Configurate), `BukkitConfigSection` will be used in this case:

```
FileConfiguration config = this.getConfig();
ConfigurationSection section = config.getConfigurationSection("test");
BukkitConfigSection wrappedConfigSection = new BukkitConfigSection(config, section);
```

We're now ready to parse the item! Most methods you will interact with are in the ItemAPI class. In this case, we will be using ItemAPI#parseItem. Let's go ahead and parse the item:

```
WrappedItem wrappedItem = ItemAPI.parseItem(wrappedConfigSection);
```

As you can see, ItemAPI returns a `WrappedItem`. This is a wrapper class that represents the item that was parsed as well as all data associated with it. You can do many things with this, but for now we'll focus on getting an `ItemStack` from this item:

```
ItemStack item = wrappedItem.getAsItemStack();
```

It's that simple! For more advanced tutorials, continue on.