The settings page allows you to configure what Sketchpad takes in and puts out.

# Paths

The paths section allows to configure your main project input. All paths are **root-relative** locations to folders in your project.

### Controllers

By defaults, Sketchpad comes configured with 3 controller folders, which show in the main Sketchpad UI:

![image](https://cloud.githubusercontent.com/assets/132681/24483406/cfbf0ac4-14ef-11e7-8cab-4881824c6155.png)

Each folder can be reordered, toggled or deleted (Careful! There is no undo) and you can add new folders too.

### Views and Assets

Your user `views` and `assets` folders provide locations to store custom assets:

![image](https://cloud.githubusercontent.com/assets/132681/24483571/1a538c94-14f1-11e7-85fa-9fe696e32dc4.png)

Your user `views` folder allows you to load Laravel Blade templates directly from your using the special package syntax:

```php
echo view('sketchpad::somefile')
``` 

Your user `assets` folder provides you with a single location from which to load styles and scripts to customise the front end (see next section)


# Assets


# Live Reload

Info about live reload



# UI