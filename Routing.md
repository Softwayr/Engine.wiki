In basic terms, routing takes the user to a specific page on the website or a specific part of the application.

## Create Routes
Before we start creating Routes, we need to use the Route class.

    use Softwayr\Engine\Route;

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

## Dynamic Routes

Sometimes you may need to show specific content depending on what information is in the path, like to show a user's profile. For this you would use Dynamic Routes.

Dynamic Routes are the same as regular Routes, except they use placeholders. These placeholders are used to gather information that is later passed to the Route's callable action as parameters.

Placeholders are defined using curly brackets `{placeholder}`, and can be named using letters only. You then define the same number of parameters in the callable function as you have placeholders and keep them in the same order. Although the placeholders and parameters do not need to use matching names, it is recommended you do this to save confusion later.

### Example Code Snippet

    Route::get('user/{name}/profile', function( $name ) {
        echo $name . "'s Profile";
    });

An example URL for this route would be `http://www.website.com/user/johndoe/profile`

## Dispatch

Once you have finished creating all your routes, and the relevent content for them, you now need to dispatch the request to the route and the content.

    Route::dispatch();