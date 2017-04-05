Sketchpad workflow entails creating and editing controllers, and interacting with them in the front-end.

![image](https://cloud.githubusercontent.com/assets/132681/24504764/649d92d2-154f-11e7-8d3f-6d896bc9ba2f.png)

## Add controllers to the project

You can [add as many folders](Settings), controllers and methods as you like. 

They do not need to be in your main controllers folder; in fact Sketchpad's [Setup](Setup) routine encourages you to install Sketchpad separately from your main site or application.

## Update your code

Anything you write in your editor will show verbatim in the front end:

- Controllers and methods will show in a list on the left
- Method name and doc comments will show as metadata on the right
- Optional method parameters will show as UI controls below that
- Echo or return data from methods to output in the UI
- Use Sketchpad Reload to update the UI with IDE changes in real time

## Interact with method parameters

![image](https://cloud.githubusercontent.com/assets/132681/24484436/29b7a9ae-14f6-11e7-9d8c-2fb14f082acb.png)

To display interactive parameter inputs in the front end from with which to pass values to the back end, 
provide pre-filled optional parameters in your method signatures:

```php
public function typeCasting($string = 'hello', $number = 1, $boolean = true)
{
    // do something with parameters
}
```

Note that Sketchpad controllers are run through the same system as standard Laravel controllers, so support dependency injection, route model binding and middleware. 

## Live reload IDE changes

If you have the companion [Sketchpad Reload](Sketchpad-Reload) module installed, as you save your files and have the results are transparently loaded back into Sketchpad. 

This 2-way update makes it quick and easy to develop code in an interactive manner.