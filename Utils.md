## Disabled
Add the @Disabled annotation to any class that would normally be automatically registered, that you don't want to be registered. For example, to a command class, or a logger implementation you don't want to be found.

## Reflections
RPF provides a small wrapper around the org.reflections library, providing the methods getSubTypesOf, and getTypesAnnotatedWith. getTypesAnnotatedWith behaves the exact same way as in the org.reflections library, however, getSubTypesOf will filter out any classes annotated with @Disabled before returning the set.