The Logback addon is by far the simplest addon RPF provides, and simply adds a Logger implementation for the SLF4J implementation of Logback. Using this module is as simple as shading it into your project, RPF will do the rest. You can get an instance of a logger via
```java
LoggerFactory#getLogger(String name)
```