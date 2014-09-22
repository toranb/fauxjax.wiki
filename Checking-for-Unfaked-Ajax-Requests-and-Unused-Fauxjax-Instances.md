When I am writing JavaScript tests I like to make sure that all requests are mocked, and ensure that I don't have any needed mocks. You can include a snippet like this in your teardown to alert you of unfaked ajax requests as well as unused fauxjax instances. The code blow is in coffeeScript because I find it to be much more readable that way. Checkout [js2coffee](http://js2coffee.org/) to easily convert it to javaScript. 

``` coffeescript
confirmFakes = ->
  for handler in $.fauxjax.unfiredFauxHandlers()
    ok(handler.fired, "Faked url not used: #{fake.url}")
  for ajaxCall in $.fauxjax.realAjaxCalls()
    ok(false, "[#{ajaxCall.type}] Ajax call not faked: #{ajaxCall.url}")
```