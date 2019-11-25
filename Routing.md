In basic terms, routing takes the user to a specific page on the website or a specific part of the application.

## Create Routes
Before we start creating Routes, we need to use the Route class.

```php
use Softwayr\Engine\Route;
```

Let's create our first Route with the static `create()` method.

```php
Route::create( $method, $path, $action, $options );
```

It takes 3 mandatory parameters, and one optional parameter. `String $method`, `String $path`, `callable $action`, and optionally `array $options`.

`$method` must be either `GET` or `POST`, any other value will default to `GET`.
`$path` is the part that appears in the URL when you want this Route to be actioned without the leading slash. (e.g. `/about` would be `about` and `/about/team` would be `about/team`, for root use an empty string)
`$action` is anything callable that is called (or actioned) when Route is accessed.
`$options` is an optional array of additional Key => Value pairs to register with the Route that can be accessed later.

### Example Code Snippet: create()

```php
// Homepage Route
Route::create( 'GET', '', function() {
    echo "Welcome to the homepage!";
});
```

### Alias Methods

Depending on your coding style, you may prefer these alias methods that do the same as `create()` but without the `$method` parameter.

**Get Routes**

```php
Route::get( $path, $action, $options );
```

**Post Routes**

```php
Route::post( $path, $action, $options );
```

### Example Code Snippet: get() and post()

```php
// Contact Form Page
Route::get( 'contact', function() {
    echo "Get in touch!";
});

// Contact Form Submission
Route::post( 'contact', function() {
    echo "Your message has been sent!";
});
```

## Route Options

The last parameter when registering a route is for an array of additional options or settings to register along with the route. You can put anything here, but a good example is to name your route to help you identify it later.

### Example Code Snippet

```php
$about_options = array(
    "name" => "about_page"
);
Route::get('about', function() {
    echo "The about page.";
}, $about_options);
```

Later you can use `find()` and only one route should be returned because only one route has that unique name.

```php
$about_page = Route::find(
    array(
        "name" => "about_page"
    )
);
```


## Dynamic Routes

Sometimes you may need to show specific content depending on what information is in the path, like to show a user's profile. For this you would use Dynamic Routes.

Dynamic Routes are the same as regular Routes, except they use placeholders. These placeholders are used to gather information that is later passed to the Route's callable action as parameters.

Placeholders are defined using curly brackets `{placeholder}`, and can be named using letters only. You then define the same number of parameters in the callable function as you have placeholders and keep them in the same order. Although the placeholders and parameters do not need to use matching names, it is recommended you do this to save confusion later.

### Example Code Snippet

```php
Route::get('user/{name}/profile', function( $name ) {
    echo $name . "'s Profile";
});
```

An example URL for this route would be `http://www.website.com/user/johndoe/profile`

## Dispatch

Once you have finished creating all your routes, and the relevent content for them, you now need to dispatch the request to the route and the content.

```php
Route::dispatch();
```

## 404 Not Found

Whether someone is snooping around for hidden content, or you have deleted something that is supposed to be there, it is always useful to let your users know they have hit a dead end where no content lives.

By default, the Softwayr Engine comes with a simple text message that will automatically be displayed when a 404 Not Found error occurs, however, you will probably want to make this look prettier and change the message.

To have your own custom 404 Not Found message and bypass the default message, create a route the same way you normally would, except this time set the path to `not_found` and the content to what you want to be displayed.

### Example Code Snippet

```php
Route::get('not_found', function() {
    echo "Sorry, nothing to be found here.";
});
```