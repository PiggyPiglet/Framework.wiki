MySQL Managers are an extension of SearchableManager, provided by the MySQL addon. When initialising your manager, you'll provide an instance of the table in the super constructor. It's paramount that the generic of your table and manager are the same, otherwise you'll likely get all sorts of horrible errors.

### Example
```java
public final class TestManager extends MySQLManager<Test> {
    public TestManager() {
        super(new TestTable());
    }

    @Override
    protected void populate(final List<Test> items) {}
}
```
The main difference is, that the manager will automatically be populated with data from the table. The list provided to populate will already contain this data.