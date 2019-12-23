Startup Registerables are probably the most complex component of RPF, as they're the only entry point for Guice's configuration in the framework. In order to understand how these work though, you need to understand some basic concepts about guice.

Guice is an annotation based dependency injection library, and on the surface, that could be as simple as doing
```java
@Inject private Class instance;
```
whenever you need an instance of something, however guice takes this a lot further, and provides a plethora of additional configuration capabilities, with it's abstract modules. Such capabilities, are custom bindings, annotated bindings, and static injections.
- Custom bindings are sort of like declaring a default implementation for an interface, which is actually exactly what we do in the case of things like the Task interface. If no custom implementation of task are found on the classpath, the DefaultTask implementation is binded to Task.class, so when you @Inject Task, you're actually injecting one of it's implementations. There is also a method which accepts a TypeLiteral instead of a class, allowing you to use type parameters on your injections. @Inject Blah<OtherBlah>
- Annotated bindings are the exact same as custom bindings, but allow for even more versatility, as you can provide another annotation which will influence what result you get. RPF mainly use these for the FileConfiguration bindings. For example, you may have an annotated binding with @Config for your main configuration file, and then you may have @Lang for your language file.
- Static injections are exactly as the name suggests, injecting a dependency when the field has a static modifier.

Although Guice can actually do a lot more than this, these are the main functions you're likely to need, and are the ones currently implemented into the StartupRegisterable/bootstrap system.

### Creating a StartupRegisterable
```java
public final class ExampleRegisterable extends StartupRegisterable {
    @Override
    protected void execute() {
        LoggerFactory.getLogger("Example").info("RPF is starting.");
    }
}
```
This is what a basic startup registerable can look like, simply logging a message to stout on execution. Here's an example which utilises guice:
```java
public final class ExampleRegisterable extends StartupRegisterable {
    @Override
    protected void execute() {
        addAnnotatedBinding(String.class, Example.class, "injectable instance");
        addBinding(Integer.class, 10);
        addBinding(new Dude("piggy"));
        requestStaticInjection(DudeUtils.class);
    }
}

@BindingAnnotation
@Target({ElementType.FIELD}) @Retention(RetentionPolicy.RUNTIME)
public @interface Example {}

public final class Dude {
    private final String name;

    public Dude(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

public final class DudeUtils {
    @Inject private Integer i;
    @Inject private static Dude dude;
    @Inject @Example private static String str;

    public static String getIteratedDudesNameAndExampleString() {
        StringBuilder builder = new StringBuilder();
        
        for (int j = 0; j < i; ++j) {
            builder.append(dude.getName()).append(" ").append(str).append("\n");
        }
    }
}
```
This setup does 4 things. First, it creates an annotated binding, injectable by doing:
```java
@Inject @Example private String str;
```
Then it creates a binding for Integer, equal to 10, injectable by:
```java
@Inject private Integer i;
```
Then the last binding it makes is one of dude, and as you can see, the interface is automatically determined by the instances class, i.e. Dude.class
```java
@Inject private Dude dude;
```
Lastly, it requests for static injection to be honoured in DudeUtils.class.

StartupRegisterable also provides the current instance of injector, which gets updated every time new bindings are made (per registerable (if it contains bindings), it won't make a new injector per binding).