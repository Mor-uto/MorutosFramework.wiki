to send/get/delete a http request we use `Requests.sendHttpRequest(RequestOptions)`
making a requestResponse variable is optional
```java
public class requestsTest {
    public void send() throws IOException {
        RequestOptions options = new RequestOptions();
        options.setRequestType(RequestOptions.requestType.GET);
        options.setURL("https://google.com/");

        RequestResponse requestResponse = Requests.sendHttpRequest(options);
    }
}

```
### RequestOptions
```java
public class testingRequestOptions {
    public RequestOptions getOptionsIdk() {
        RequestOptions options = new RequestOptions();
        
        //Setters
        options.setRequestType(/*GET/POST/DELETE*/);
        options.setURL("URL HERE AS STRING");

        //Getters
        RequestOptions.requestType requestType = options.getRequestType();
        URL url = options.getUrl();
        String urlString = options.getUrlAsString();

        return options;
    }
}
```
### RequestResponse
a class with information from your http request