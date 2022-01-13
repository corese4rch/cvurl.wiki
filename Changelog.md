## What's new in 1.5.1

### Dependency Upgrades

* Jackson Databind - 2.13.1 (This version fixes the [DoS](https://security.snyk.io/vuln/SNYK-JAVA-COMFASTERXMLJACKSONCORE-2326698) issue)
* SLF4J API - 2.0.0-alpha5
* Mockito Core - 4.2.0
* JUnit - 5.8.2
* Sonar Maven Plugin - 3.9.1.2184
* JavaDoc Maven Plugin - 3.3.1


---

## What's new in 1.5

### Proxy Improvements

Have you ever had a situation when you need to send requests through a proxy only for specific URLs? If so, this feature is for you. Previously, you needed to create a separate client for these situations. Below you can find an example.

```Java

    public static void main(String[] args) {
        // Without Proxy
        CVurl cVurlWithoutProxy = new CVurl();

        Response<String> responseForCVurlWithoutProxy = cVurlWithoutProxy.get("https://example.org/example")
                .asString()
                .orElseThrow();

        System.out.println(responseForCVurlWithoutProxy.getBody());

        // With Proxy
        CVurlConfig cVurlConfig = CVurlConfig.builder()
                .proxySelector(ProxySelector.of(new InetSocketAddress("localhost", 5000)))
                .build();
        
        CVurl cVurlWithProxy = new CVurl(cVurlConfig);

        Response<String> responseForCVurlWithProxy = cVurlWithProxy.get("https://example.org")
                .asString()
                .orElseThrow();

        System.out.println(responseForCVurlWithProxy.getBody());
    }

```

Yes, yes, we know what you think about it. Fortunately, this is no longer necessary. Take a look at the example below. As you can see, you can use the same client to send requests with and without a proxy. It's just awfully convenient, isn't it?

```Java
    public static void main(String[] args) {
        CVurl cVurl = new CVurl();

        // Without Proxy
        Response<String> responseForRequestWithoutProxy = cVurl.get("https://example.org/test")
                .asString()
                .orElseThrow();

        System.out.println(responseForRequestWithoutProxy.getBody());

        // With Proxy
        Response<String> responseForRequestWithProxy = cVurl.get("https://example.org")
                .proxy(CVurlProxy.of("localhost", 5000))
                .asString()
                .orElse(new Response<>(null));

        System.out.println(responseForRequestWithProxy.getBody());
    }
```

### HEAD and OPTIONS HTTP Methods Support

As of this version, you can send OPTIONS and HEAD requests using cVurl.

_An example with the OPTIONS HTTP method:_
```Java
    public static void main(String[] args) {
        CVurl cVurl = new CVurl();

        Response<String> response = cVurl.options("https://example.org")
                .asString()
                .orElseThrow();

        System.out.println(response.status());
    }
```
_An example with the HEAD HTTP method:_
```Java
    public static void main(String[] args) {
        CVurl cVurl = new CVurl();

        Response<String> response = cVurl.head(Url.of("https://example.org").create())
                .asString()
                .orElseThrow();

        System.out.println(response.status());
    }
```

### Documentation Updates

The project documentation has been revised and improved.

### Dependency Upgrades

* Jackson 2.12.4
* Slf4j 2.0.0-alpha2

### Deprecations and Removals

* The ```builder``` method that accepts an instance of ```HttpClient``` in ```CVurlConfig``` has been deprecated to support the proxy-per-request functionality. 
* The ```setIsLogEnable``` method in ```CVurlConfig``` has been deprecated in favor of the newly added ```setLogEnabled``` method. 
* The constructor that accepts an instance of ```HttpClient``` in ```CVurl``` has been deprecated to support the proxy-per-request functionality. 
* The ```createHttpClient``` method in ```CVurlConfig``` has been removed.
* The ```timeout``` method in ```RequestBuilder``` has been removed.
* Multiple deprecated constructors in ```CVurl``` have been removed.

---
## v1.4
1. Breaking changes: for better Spring compatibility we have changed our Configuration.class -> CVurlConfig.class
2. Dependencies upgrade

## v1.3
1. Refactored dependency scope, since we found some leaking of JUnit into your project

## v1.2
1. Ability to parse the response body to nested generic type
   ```Java
   public static void main(String[] args) {
     var cvurl = new CVurl();
  
     //imagine you need to parse response as List of instances of some data class User
     //now you can do it with no fuss
     List<User> resultUsers = cvurl.get(url)
             .asObject(new BodyType<List<User>>() {}, HttpStatus.OK)
             .orElseThrow(RuntimeException::new);
   }
   ```
2. More convenient and stylish configuration management

   First I would like to give a little bit of introduction to what can look like not a large switch but in reality, will be a great asset to the ease of use for developers and ease of further development for us.

   So what we tried to achieve introducing those changes:
   * **Better scoping**
   
     We provided a clean separation of configuration scopes providing general per `CVurl` instance `CVUrlConfiguration` and more specific per request `RequestConfiguration`. `CVurlConfiguration` contains central gears to maintain our wrapper such as `HttpClient`, `GenericMapper`, and so on. `RequestConfiguration`, on the other hand, is newly created on each request and serves as a context for different properties of requests such as `requestTimeout`, `acceptCompressed`, and so on. I like to think about it this way:
      * One `CVurlConfiguration` per single instance of `CVurl`.
      * `CVurlConfiguration`, as well as central components of the system, contains an instance of `RequestConfiguration` which values will be used as default properties of `RequestConfiguration` created from this `CVurl`. On each sending of actual request (asObject(), asString(), ...) new instance of `RequestConfiguration` will be created with default properties provided by central global `RequestConfiguration` from `CVurlConfiguration`. So...
      * You can control global default properties for all requests, as well as separate property for each separate request, dude! Wow, so much control. Nice...
   * **Ability to micro-control but not a necessity to micro-control**
   
     We don't force our users to micro-control everything in order to achieve great performance, we give you the ability to toggle setups with no fuss on a high level and to give specific configurations for specific requests only when is needed.
   * **Ability for us to grow quickly and provide more excellent improvements to `CVurl`**
   * **It's so damn easy!**

     Nice, but what about KISS, dude, users just wanna chill they don't want to be perplexed by the atrocious hardship of caring about all this stuff, man - this is what you probably could say. And I would reply to you with great confidence: it's easy as pie, relax and just see for yourself:
     ```Java
     private HttpClient httpClient = HttpClient.newHttpClient();
     private GenericMapper genericMapper = MapperFactory.createDefault();
 
     @Test
     public void sexyTest() {
         //so you are a simple man and for you simple HTTP needs you need a simple instrument
         //like this one
         var cVurl = new CVurl();
         //that's all! here you go, run explore the worldwide web, boy
 
         //nice, I see you have your own instances of HttpClient and GenericMapper
         //great, let's build our brand new CVurl with it.
         var cVurl = new CVurl(Configuration.builder(httpClient)
                 .genericMapper(genericMapper)
                 .build());
 
         //now let's make it a lil bit cooler, let's add some requestTimeout
         //so you don't have to wait for her reply all day because of a bad connection.
         //this time let's also create our own httpClient, how about that sounds ?
         var cVurl = new CVurl(Configuration.builder()
                 .executor(Executors.newFixedThreadPool(3))
                 .requestTimeout(Duration.ofSeconds(5))
                 .build());
         //you see how nice it is, you configured your CVurl and by the way you configured and created your brand new HttpClient.
 
         //but hey your mate's server always reply in 10 seconds, how would you communicate?
         //dont worry, buddy, we got you covered, you can configure specific requests
         // with great ease and comfort. Let's say we use just created CVurl
         cVurl.get("http://slow.mate.server.com")
                 .header("password", "chinchila")
                 .requestTimeout(Duration.ofSeconds(15)) //now you can wait for slow server as much as you need  (you better not though)
                 .asString();
     }
     ```