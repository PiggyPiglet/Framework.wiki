Shutdown registerables are far more simple than Startup registerables, as no child injectors need to be made. The only method you need to override is execute(), the same way you do in a startup registerable. Injector isn't provided to the registerable, and you should avoid running anything that takes particularly long on shutdown.

```java
public final class ExampleShutdown extends ShutdownRegisterable {
    @Override
    protected void execute() {
        LoggerFactory.getLogger("Shutdown").info("RPF is shutting down.");
    }
}
```