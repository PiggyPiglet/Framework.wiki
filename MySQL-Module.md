The MySQL addon is a bit different to the other modules RPF has, and doesn't necessarily change any of the core functionality (apart from adding a new manager type), but rather acts as an API. There are 4 parts of the API, MySQLUtils, MySQLComponents, Tables, and MySQLManagers.

### Configuration
On the application's startup, a file called mysql.json will be created, where you can configure your mysql connection, including a field for username, password, database, and host. By default, the host will use the port 3306, you can specify otherwise manually however.

You'll also need to specify, the names of your tables, in the same order as declared in your schema.sql.

The save-interval field is how often your managers will save their data to their tables.

### MySQLUtils
I don't recommend directly interacting with MySQLUtils, as it may be confusing, however it is open in the api. No need to get an instance via guice or any other means, all the public methods inside are static.

### MySQLComponents
MySQLComponents are just a collection of classes, that allow you to construct queries in a user friendly way, in a builder-like format (chaining methods). For example,
```java
RowGetter.builder("table").location(KeyValueSet.builder().key("test").value("test").build()).build().get();
```
The above would return a CompletableFuture<DbRow> of a row with the column "test" equal to the value "test".

Although this is a step above interacting directly with MySQLUtils, you still shouldn't directly interact with it, instead use a Table.

### Tables
Tables are the highest level connection to your database you'll have in your project, and provide easy access to all MySQLComponent Builders, pre-populating them with your table name, and even providing default methods for some trivial tasks, such as getting all rows, and saving a type to the database.

When extending table, there's 3 things you'll need to implement. The table name, which is provided in the super constructor, a rowToType method, which converts a DbRow into your type (provided to Table via generics), and a typeToRow method, which converts your type to a KeyValueSet.

Here's an example of a table, for a database containing peoples' name, and age.
```java
public final class PeopleTable extends Table<Person> {
    public PeopleTable() {
        super("people");
    }

    @Override
    protected Person rowToType(DbRow row) {
        return new Person(row.getString("name"), row.getInt("age"));
    }

    @Override
    protected KeyValueSet typeToRow(Person person) {
        return KeyValueSet.builder()
                .key("name").value(person.getName())
                .key("age").value(person.getAge())
                .build();
    }
}
```
Something to note, as you can see Table accepts (and requires) a generic type, which should extend SearchUtils.Searchable as tables are made to be used with managers.

### MySQL Managers
The addon provides a new type of Manager, the MySQLManager, which is simply a manager that handles a portion of the population process for you. We use managers, because the Table's don't actually store any data. All data you retrieve from them is gotten live from the database.

When initializing the manager, you provide an instance of the table in the super constructor (do not get table instances via guice, use `new`). Also note, your table generic and manager generic must be the same type. The manager will then handle the process of getting all the data from the table, and populating the items list for you. After this process is done, your custom setup method will be called. MySQLManager also provides a save method, which saves all data in the manager to it's corresponding table.

Here's an example of what your PeopleManager may look like:
```java
@Singleton
public final class PeopleManager extends MySQLManager<Person> {
    public PeopleManager() {
        super(new PeopleTable());
    }

    @Override
    protected void populate(List<Person> items) {}
}
```

### Schematic file
The addon will automatically generate your tables and their schematics, if the config is provided with the table names, and a schema.sql file is embedded into the jar's root. The schema.sql should be standard SQL format, but split the table creations by a -. For example,
```SQL
CREATE TABLE `people` (
  `id` SMALLINT NOT NULL AUTO_INCREMENT,
  `name` TEXT NULL,
  `age` TINYINT NULL,
  PRIMARY KEY (`id`)
) COLLATE = 'utf8_general_ci' ENGINE = InnoDB;

-

CREATE TABLE `animals` (
  `id` SMALLINT NOT NULL AUTO_INCREMENT,
  `name` TEXT NULL,
  `eye-count` TINYINT NULL,
  PRIMARY KEY (`id`)
) COLLATE = 'utf8_general_ci' ENGINE = InnoDB;
```
Then, in your mysql.json, the tables field would look like
```json
"tables": [
  "people", "animals"
]
```