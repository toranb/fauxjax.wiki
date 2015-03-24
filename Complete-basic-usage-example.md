# Basic usage example

This `html` file demonstrates a simple usage of fauxjax to provide a json response for an endpoint that doesn't yet exist.

``` html
<!DOCTYPE html>
<html>

  <head>
    <meta charset="utf-8" />
    <title>Fauxjax Example</title>
    <!-- Include both jQyery and Fauxjax -->
    <script src="https://code.jquery.com/jquery-2.1.1.js"></script>
    <script src="https://rawgit.com/JarrodCTaylor/fauxjax/master/dist/fauxjax.min.js"></script>
  </head>

  <body>
    <div id="faux-data"></div>
    <script>
      // Create a fauxjax handler to return the fake response
      $.fauxjax.new({
        request: {
          method: "GET",
          url: "/faux-request"
        },
        response: {
          content: {fauxResponse: "This is fake data returned by fauxjax"}
        }
      })

      // The ajax call will now get the data returned from our fauxjax handler
      $.ajax({
        method: "GET",
        url: "/faux-request",
        success: function(data, textStatus, xhr) {
          $("#faux-data").html("<h3>Faux Response:</h3> " + data.fauxResponse);
        }
      });
    </script>
  </body>

</html>
```