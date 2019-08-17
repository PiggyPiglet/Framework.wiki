RPF is extremely easy to initialise, on any project. The first step is to get an instance of FrameworkBuilder, which can be done via
```java
Framework.builder()
```
Do not create the builder via any other means, this is the only way you should create a FrameworkBuilder. Once you've got a builder instance, there's several fields you'll need to fill. The required ones are the main class, the package, and the command prefix. Optional ones currently include startup registerables, shutdown registerables, and files. Once the configuration is done, you can build and begin the bootstrap process by chaining build() and init().<br/>
Here's an example:
```java
public final class Example {
    public static void main(String[] args) {
        Framework.builder()
                .main(Example.class)
                .pckg("me.piggypiglet.example")
                .commandPrefix("!")
                .build()
                .init();
    }
}
```
It's that simple, from there, RPF will find and register anything that's registerable, enable addons, generate files, etc.

NOTE: To have multiple files, simply chain the file method.