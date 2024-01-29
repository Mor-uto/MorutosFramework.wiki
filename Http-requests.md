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