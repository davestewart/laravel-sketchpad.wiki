Sketchpad has some basic functionality to set administrative privileges.

## Admin file

Sketchpad installs a permissions file to:

    storage/sketchpad/admin.json

It contains the following settings:

```json
{
    "setup": true,
    "settings": true
}

```

You can manually edit these values to `false` to prevent [Setup](Setup) being re-run, or the [Settings](Settings) page from showing.

## Per-user overrides

If you want to override settings per user, you can set values in your `AppServiceProvider::boot()` which Sketchpad will merge with the above settings when it loads:

```php
SketchpadServiceProvider::set('admin.settings', false);
SketchpadServiceProvider::set('admin.setup', false);
```