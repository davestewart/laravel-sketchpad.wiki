Sketchpad has some basic functionality to enable administrative privileges to bet set.

## Admin file

Sketchpad installs a permissions file to:

    storage/sketchpad/admin.json

The contents of it are so:

```json
{
    "setup": true,
    "settings": true
}

```

You can manually edit these values to `false` to prevent [Setup](Setup) being re-run, or the [Settings](Settings) page from showing.

## Per-user overrides

If you want to override settings per user, you can set session variables which Sketchpad will merge with the above settings when it loads.

To override values, include the following as required in your `AppServiceProvider::boot()`:

```php
\Session::put('sketchpad.admin.settings', false);
\Session::put('sketchpad.admin.setup', false);
```