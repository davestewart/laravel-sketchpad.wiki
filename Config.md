The configuration settings for Sketchpad are stored in `config/sketchpad.php`:

```php
<?php return
[
    // sketchpad route
    'route'         => 'sketchpad/',

    // array of controller folders, add as many as you see fit
    'paths'         =>
    [
        'project'   => 'sketchpad/controllers/',
        'demo'      => 'vendor/davestewart/sketchpad/src/demo/'
    ],

    // sketchpad views folder, accessible via 'sketchpad::path.to.file'
    'views'         => 'sketchpad/views/',

    // public assets folder for sketchpad resources
    'assets'        => 'vendor/sketchpad/',

    // any middleware you want to run on sketchpad routes
    'middleware'    => null,
];
```

Once installed, you shouldn't need to touch this file, but you may:

- Add or remove controller paths, the contents of which will display on the left
- Add middleware, which will be run before loading any sketchpad route