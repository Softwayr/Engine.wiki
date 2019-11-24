In basic terms, routing takes the user to a specific page on the website or a specific part of the application.

## Create Routes
Let's create our first Route with the static `create()` method.

    Route::create( $method, $path, $action, $options );

It takes 3 mandatory parameters, and one optional parameter. `String $method`, `String $path`, `callable $action`, and optionally `array $options`.

`$method` must be either `GET` or `POST`, any other value will default to `GET`.
`$path` is the part that appears in the URL when you want this Route to be actioned without the leading slash. (e.g. `/about` would be `about` and `/about/team` would be `about/team`, for root use an empty string)
`$action` is anything callable that is called (or actioned) when Route is accessed.
`$options` is an optional array of additional Key => Value pairs to register with the Route that can be accessed later.

### Example Code Snippet: create()

    // Homepage Route
    Route::create( 'GET', '', function() {
        echo "Welcome to the homepage!";
    });

### Alias Methods

Depending on your coding style, you may prefer these alias methods that do the same as `create()` but without the `$method` parameter.

**Get Routes**
    Route::get( $path, $action, $options );

**Post Routes**
    Route::post( $path, $action, $options );

### Example Code Snippet: get() and post()

    // Contact Form Page
    Route::get( 'contact', function() {
        echo "Get in touch!";
    });
    
    // Contact Form Submission
    Route::post( 'contact', function() {
        echo "Your message has been sent!";
    });