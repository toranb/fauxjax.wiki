When I am writing JavaScript tests I like to make sure that all requests are mocked, and ensure that I don't have any unneeded mocks. You can include a snippet like this in your teardown to alert you of unfaked ajax requests as well as unused fauxjax handlers.

``` javascript
export default function() {
  $.fauxjax.unfired().forEach(function(handler) {
    console.log("Faked url not used: " + handler.request.url);
    console.log("Fake Details: ");
    console.log("  Method: " + handler.request.method);
    console.log("  Headers: " + _.pairs(handler.request.headers));
    console.log("  Data: " + handler.request.data);
  });
  $.fauxjax.unhandled().forEach(function(ajaxCall) {
    console.log("[" + ajaxCall.type + "] Ajax call not faked: " + ajaxCall.url);
    console.log("Real Details: ");
    console.log("  Method: " + ajaxCall.method);
    console.log("  Headers: " + _.pairs(ajaxCall.headers));
    console.log("  Data: " + ajaxCall.data);
  });
}
```