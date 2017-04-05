Sketchpads shows a verbatim view of your controller configuration on the front-end.

![image](https://cloud.githubusercontent.com/assets/132681/24504764/649d92d2-154f-11e7-8d3f-6d896bc9ba2f.png)

In the UI:

- The controllers list shows on the far left
- The method from each controller show next to that
- The parameters and comments from each method show in the top section on the right
- The result of each method call show on in the bottom section on the right

## Interactive method parameters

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

## Live updating

If you have the companion [Sketchpad Reload](Sketchpad-Reload) module installed, as you save your files and have the results are transparently loaded back into Sketchpad. 

This 2-way update makes it quick and easy to develop code in an interactive manner.