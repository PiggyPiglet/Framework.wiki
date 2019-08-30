RPF provides a config API extremely similar to Bukkit's, although without support for editing. They're configs, not your database. The FileManager also supports regular files, which are parsed into a FileWrapper, which has methods to get the og file object, and the file's raw content as a string.

### Creating a file
Files should be initialised during startup, via the file method in FrameworkBuilder. Example usage is as follows:
```java
Framework.builder()
        ...
        .file(true, "config", "/config.json", "./config.json", Config.class)
        .file(false, "license", "/license.txt", "./license.txt", License.class)
        ...
```
The first param is whether the file is a config or not, the latter meaning it won't be ran through the FileConfigurationFactory, and will be stored as a FileWrapper in the FileManager. The second param is the name it'll be referenced by in the FileManager, third is it's internal path (path of the file in the jar), fourth is the external path it'll be made at, and fourth is the annotation it'll be binded to. An example of using both of these is:
```java
@Inject @Config private FileConfiguration config;
@Inject @License private FileWrapper license;

public void send(User user) {
    if (config.getBoolean("send-license", false)) {
        user.sendMessage(license.getFileContent());
    }
}
```

### Config information
The config implementation your config is binded to will be determined by the file's extension. If no matching config implementation can be found, BlankFileConfiguration will be used, where "null" values are provided for every method.

*"null" values aren't actually null, they're just null safe values.*