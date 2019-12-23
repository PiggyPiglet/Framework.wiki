## Disabled
Add the @Disabled annotation to any class that would normally be automatically registered, that you don't want to be registered. For example, to a command class, or a logger implementation you don't want to be found.

## Reflection
There's also a ReflectionUtils class, this doesn't have anything to do with the reflections library though. It simply provides a method to get a class's generic, as a class. For example,
```
public final class GenericTest extends GenericableExtension<Test> {
    public GenericTest() {}
}
```
Running ReflectionUtils#getClassGeneric on this class, would return Test.class.

## Annotations
RPF provides an @Config annotation your can bind to your config if you want to.

## Strings
StringUtils provides a multitude of different utilities that making testing against strings, and patterns a breeze. There's two kinds of main boolean methods in the class, withAny, and anyWith. There's two terminologies to learn here, elements, and triggers. Elements are checked against triggers, if one element matches the trigger(s), true is returned.

**withAny**: One element, multiple triggers. The one element is tested against all the triggers, if at least one matches, true is returned.
**anyWith**: One trigger, multiple elements. The elements are tested against the trigger, if the trigger matches any, true is returned.

With this in mind, there's implementations for both of those types for startsWith, contains, endsWith, and matches. All implementations are case insensitive.

### Format
The format method in StringUtils is basically a glorified String.format wrapper, with some interpolation with the lang system. The goal is, to be able to interpolate LangEnum's with normal strings. Ideally this method wouldn't exist, as you'd override LangEnum.toString(), and just make it return the path's value. However, due to the fact the lang system is based around enums, and enums can't extend classes, they can only implement interfaces, and then that interfaces can't override toString, this is the only way we can achieve interpolation. Basically, the idea is, instead of using + to interpolate, use ,. Going back to the String.format point, this format method supports the %s and %\<num\>$s variable types from String.format.

Examples:
```java
// Lang.TEST = "Hello %s."
StringUtils.format(Lang.TEST, "World") // Hello World.
// Lang.TEST = "Hello %s." | Lang.TEST2 = "World"
StringUtils.format(Lang.TEST, Lang.TEST2) // Hello World.
// Lang.TEST = "Big" | Lang.TEST2 = "World"
StringUtils.format("Hello %s %s.", Lang.TEST, Lang.TEST2) // Hello Big World.
StringUtils.format("Hello %s.", "World") // Hello World.
```

Variables are distinguished from regular concatenations by counting the occurences of %s in the entire thing joined together into one string. It then finds the highest value of %\<num\>$s, and compares the two, then stores whichever value is higher. Whatever the count ends up being, that amount of objects are taken off the end of the varargs.

## Maps
The main feature of the Maps util class, is it's Builder functionality. The builder allows developers to create maps intuitively, and can also be embedded into other builders. There are 4 ways to get an instance of the Builder class, two for embeddable usage, 2 for general usage. The main difference between embeddable and general is the return type on the build method. If using embeddable, the build method will return whatever the parent builder has configured it to return, and a function will be ran to transfer the built map into the parent builder's values. With general usage, the build method will simply return your constructed Map instance.

There is also a flatten utility for streams, a recursive object mapper, and a function to get objects that are buried under several layers of maps.

