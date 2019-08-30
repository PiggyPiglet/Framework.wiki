## Disabled
Add the @Disabled annotation to any class that would normally be automatically registered, that you don't want to be registered. For example, to a command class, or a logger implementation you don't want to be found.

## Reflections
RPF provides a small wrapper around the org.reflections library, providing the methods getSubTypesOf, and getTypesAnnotatedWith. getTypesAnnotatedWith behaves the exact same way as in the org.reflections library, however, getSubTypesOf will filter out any classes annotated with @Disabled before returning the set.

There's also a ReflectionUtils class, this doesn't have anything to do with the reflections library though. It simply provides a method to get a class's generic, as a class. For example,
```
public final class GenericTest extends GenericableExtension<Test> {
    public GenericTest() {}
}
```
Running ReflectionUtils#getClassGeneric on this class, would return Test.class.

## Annotations
RPF provides an @Config annotation your can bind to your config if you want to.

*an is correct grammer assuming you say the @ as `/at,ət/` (at)*