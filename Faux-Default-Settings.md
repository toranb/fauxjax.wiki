# Default Settings

The following are the default settings for Fauxjax. That is when creating a Fauxjax handler this is what you will get if you don't define a field. 

``` javascript
$.fauxjax.settings = {
    status:        200,
    statusText:    "OK",
    responseTime:  0,
    isTimeout:     false,
    contentType:   'application/x-www-form-urlencoded; charset=UTF-8',
    responseText:  '',
    headers:       {'content-type' : 'application/x-www-form-urlencoded; charset=UTF-8'}
    };
```

# Creating Global Defaults

It’s also possible to define global defaults for all Fauxjax requests by overwriting the $.fauxjax.settings object.

For example to simulate latency from the server in responding to your ajax requests you would increase the value of `responseTime`. 
``` javascript
$.fauxjax.settings.responseTime = 5000;
```

Or use json for the default contentType
``` javascript
$.fauxjax.settings.contentType = 'application/json';
```