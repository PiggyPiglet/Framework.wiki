The RPF Bukkit addon adds implementations for all of the extendable core features, which currently includes, logging, commands, configuration, users, and task managing. When using this module, make sure to include the spigot maven repository in your build tool config, also, you won't need to also include the core, as this already includes it.

### Commands
When using the Bukkit addon, commands will be automatically registered into craftbukkit's commandmap. This means you don't need to register your commands in the plugin.yml. The command registered is what you set your commandPrefix to in the FrameworkBuilder.

### Logging
Using this addon will set Bukkit's logger as the default logger in RPF, however, since Bukkit's logger implementation doesn't support using custom names, it'll simply show your plugin's prefix (if set in plugin.yml). Due to this, using LoggerFactory#getLogger is undesirable, as it accepts an argument that doesn't get used, thus, the Bukkit logger is binded to me.piggypiglet.framework.logging.Logger in guice, and is injectable. Code wise, instead of doing
```java
private static final Logger LOGGER = LoggerFactory.getLogger("Cool Class");
```
You'd be doing
```java
@Inject private Logger logger;
```

### User
When sending a message using the User interface, when the Bukkit addon is shaded in, colour codes will automatically be replaced, so go crazy!

### Configurations
The addon provides an implementation for Bukkit's FileConfiguration, however it's fairly lacklustre and doesn't provide editing capabilities. This may change in the future, but it's not necessarily planned.

### Events
The addon will scan for any classes that extend Listener at startup, and register them in the plugin manager.