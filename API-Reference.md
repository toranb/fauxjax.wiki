# API

The Fauxjax API is rather simple. You can create fauxjax handlers, clear all fauxjax data, remove individual fauxjax handlers, retrieve an array of all the real ajax calls that have occurred, and retrieve an array of all the unused fauxjax handlers. 

## Creating Fauxjax Handlers 
* `$.fauxjax.newHandler(settings)`
  * `settings`: An object which defines the settings to use for the faked request.
      * `url`: A string specifying the url that you want to fake.
      * `type`: A case-insensitive string specifying what HTTP method to match.
      * `data`: An object matching post data.
      * `headers`: An object whose keys are used as additional headers returned from the faked request.
      * `status`: An integer that specifies a valid HTTP response code.
      * `statusText`: A string that specifies the human readable HTTP response code description.
      * `responseTime`: An integer that specifies simulated request latency (in milliseconds).
      * `isTimeout`: A boolean that specifies if fauxjax will force a timeout on the request.
      * `contentType`: A string which specifies the content type for the response.
      * `responseText`: A string or object specifying the return data for the request.

## Clearing Fauxjax
* `$.fauxjax.clear()`: Removes all fauxjax handlers and resets fauxjax arrays.
* `$.fauxjax.removeHandler(id)`: Remove a single fauxjax handler. `id` is the string returned from `$.fauxjax.newHandler()`.

## Request Statistics
* `$.fauxjax.unfiredHandlers()`: An array containing all faux handlers that have not been used.
* `$.fauxjax.realAjaxRequests()`: An array containing all unmocked Ajax calls that were made.