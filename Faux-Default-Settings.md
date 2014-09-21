# Default Settings

The following are the default settings for Fauxjax. That is when creating a Fauxjax handler this is what you will get if you don't define a field. 

``` javascript
$.fauxjax.settings = {
    status:        200,
    statusText:    "OK",
    responseTime:  500,
    isTimeout:     false,
    contentType:   'text/plain',
    responseText:  '',
    headers:       {'content-type' : 'text/plain'}
    };
```

# Creating Global Defaults

It’s also possible to define global defaults for all Fauxjax requests by overwriting the $.fauxjax.settings object.

For example to speed up your tests you would possibly want to set `responseTime` to zero. 
``` javascript
$.fauxjax.settings.responseTime = 0;
```

Or use json for the default contentType
``` javascript
$.fauxjax.settings.contentType = 'text/json';
```