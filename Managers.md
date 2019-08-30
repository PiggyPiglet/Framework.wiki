Custom managers in RPF are exactly as the name suggests, managers. They manage and store all instances of a specific object type in the one class, for your convenience. For example, a PeopleManager, storing all instances of a Person. To create such a class is fairly simple, and the only code you have to write is the population process, everything else is handled for you, even complex tasks such as searching!

Start off with creating an object; the object that you wish to store in your manager. Here's an example:
```java
public class Person {
    private final String name;
    private final int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
```
As you can see, it's really nothing special, and is literally just a normal data object. From there, you can move onto making the manager itself.

When extending Manager, you need to provide a generic; your stored object. Inside the class, there's only one method you need to override, the populate method. The populate method will provide you with a list, which you should populate with any data. The list will then be stored in the class, and can be accessed at any time via the `items` field. Do not access this field in the population method though, use the list provided. You'll also need to add the `@Singleton` annotation to any manager class you make, in order to ensure only one instance of each manager is present in Guice.
```java
@Singleton
public final class PeopleManager extends Manager<Person> {
    @Inject @Config private FileConfiguration config;

    @Override
    protected void populate(List<Person> items) {
        config.getConfigList("people").forEach(p -> items.add(new Person(p.getString("name"), p.getInt("age")));
    }
}
```
The above code is an example of what a manager may look like. In this example, the manager will be populated with a list from a configuration.

### SearchableManager
SearchableManager is an implementation of Manager provided in the core. It doesn't modify any existing functionality, but adds a method, SearchableManager#search. In order to do this, you need to ensure your generic extends SearchUtils.Searchable, and overrides the getName method, which will be used for comparing string similarity to other searchables. The search method will return an immutable list of the results, in order of most similar to least similar.