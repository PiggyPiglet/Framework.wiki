Similarly to the Bukkit module, the JDA addon provides several implementations for apis in the core. The exclusion would be task managing and logging however, as JDA does not provide it's own implementations for either of these. As a result of which, I'd recommend using the logback module for logging, and the default task implementation in core will suffice for task handling.

When including the JDA module, including the core aswell is not necessary, however you will need to specify the jcenter repo for the correct version of JDA to be downloaded.

### Events
Just like the Bukkit addon, the JDA addon will find any classes that extend/implement ListenerAdapter or EventListener, and register them in the JDABuilder.

### Configuration
On the application's first start, the addon will generate an external file called bot.json, where you can set your bot's token and activity. This is currently the only way to specify the token.

### Bindings
The addon will create a binding of JDA which can be injected into any class.
```java
@Inject private JDA jda;
```