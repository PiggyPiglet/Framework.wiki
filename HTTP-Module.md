The HTTP addon isn't your typical HTTP server, it's currently only meant for creating ratelimitless JSON based web APIs. It does this rather simply, a normal HTTP server is created using the NanoHTTP library, and then it simply loops through all the available routes and executes any matches with the inputted parameters (url based). A JSON header is automatically added if a route is found, if not, a default configurable html page will be shown.

### Routes
Like commands, and most other components in RPF, Routes are simple to make an require no manual registration. When creating a route, there's two things you need to set, first the route itself, then the provide method.
```java
public final class TestRoute extends Route {
    public TestRoute() {
        super("test");
    }

    @Override
    protected String provide(Map<String, List<String>> params) {
        return "{\"test\":\"test\"}";
    }
}
```
Keep in mind, your route will also provide you an instance of GSON with pretty printing set to true, access it via the protected `gson` field. Do not include a slash in the beginning of your route, this will be automatically appended elsewhere. In production, your route will look like this, `http://ip:port/your route`.

Alone, this sort of setup isn't especially useful, but in conjunction with the manager API, it's incredibly useful. For example, you'd have a searchable person manager, then you could simply inject the person manager into the route, and provide a way of searching a person by their name via web. 

### Configuration
The HTTP addon will automatically generate a http.json config, and an index.html file. Configure your port/ip in http.json, and your default html content in index.html.