The settings page allows you to configure what Sketchpad takes in and puts out.

# Paths

The paths section allows to configure your main project input. All paths are **root-relative** locations to folders in your project.

### Controllers

By defaults, Sketchpad comes configured with 3 controller folders, which show in the main Sketchpad UI:

![image](https://cloud.githubusercontent.com/assets/132681/24483406/cfbf0ac4-14ef-11e7-8cab-4881824c6155.png)

Each folder can be reordered, toggled or deleted (Careful! There is no undo) and you can add new folders too.

### Views and Assets

These folders provide locations to store and retrieve custom assets:

![image](https://cloud.githubusercontent.com/assets/132681/24483571/1a538c94-14f1-11e7-85fa-9fe696e32dc4.png)

You can load Blade templates from your `views/` folder using the special package syntax `view('sketchpad::somefile')` 

Script and style files you place in your `assets/` folder will be available to be loaded into the main Sketchpad UI (see next section).


# Assets

Sketchpad allows you to load custom assets into the main Sketchpad UI, to perhaps interact with back end code, or even modify the UI.

Simply list assets locally (using the special `/sketchpad/user/` path, or globally, perhaps using a CDN:

```
/sketchpad/user/styles.css
/sketchpad/user/scripts.js
/sketchpad/user/my-custom-lib.js
https://cdnjs.cloudflare.com/ajax/libs/moment.js/2.18.1/moment.min.js
```

Note that user assets are loaded via a binary passthrough, and not directly from the filesystem.

# Live Reload

Info about live reload



# UI