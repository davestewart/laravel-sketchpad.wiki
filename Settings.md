The settings page allows you to configure what Sketchpad takes in and puts out.

# Paths

The paths section allows to configure your main project input. All paths are **root-relative** locations to folders in your project. When entering paths, an indicator will tell you if the path is valid.


### Controllers

By defaults, Sketchpad comes configured with 3 controller folders, which show in the main Sketchpad UI:

![controllers](https://cloud.githubusercontent.com/assets/132681/24483406/cfbf0ac4-14ef-11e7-8cab-4881824c6155.png)

Each folder can be reordered, toggled or deleted (Careful! There is no undo). 

Click the "Add path" button to add new **name:path** pairings.

### Views and Assets

These folders provide locations to store and retrieve custom assets:

![views and assets](https://cloud.githubusercontent.com/assets/132681/24483571/1a538c94-14f1-11e7-85fa-9fe696e32dc4.png)

You can load Blade templates from your `views/` folder using the special package syntax `view('sketchpad::somefile')` 

Script and style files you place in your `assets/` folder will be available to be loaded into the main Sketchpad UI (see next section).


# Assets

Sketchpad allows you to load custom assets into the main Sketchpad UI, to perhaps interact with back end code, or even modify the UI.

Simply list assets locally (using the special `/sketchpad/user/` path, or globally, perhaps using a CDN:

![assets](https://cloud.githubusercontent.com/assets/132681/24483986/ad51fa24-14f3-11e7-9338-d32e971ef116.png)

Note that user assets are loaded via a binary passthrough, and not directly from the filesystem, so there is no need for these assets to be in your `public/` folder.

# Reloading

Resources and assets can be reloaded via the companion **Sketchpad Reload** module:

![image](https://cloud.githubusercontent.com/assets/132681/24484322/8a4d45cc-14f5-11e7-854d-29ad1a0e772f.png)

Full installation and configuration information is available on its [GitHub](https://github.com/davestewart/laravel-sketchpad-reload) page.

# UI

Finally, you can update various front end components using the UI controls provided at the bottom of the settings page.