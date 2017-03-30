Editing controllers is also easy.

Configured controllers in the back end are mirrored 1:1 in the front end:

- The controllers list shows on the far left
- The method from each controller show next to that
- The parameters and comments from each method show in the top section on the right
- The result of each method call show on in the bottom section on the right

![image](https://cloud.githubusercontent.com/assets/132681/24484436/29b7a9ae-14f6-11e7-9d8c-2fb14f082acb.png)

To display interactive parameter inputs in the front end from with which to pass values to the back end, 
provide pre-filled optional parameters in your method signatures:

```php
public function typeCasting($string = 'hello', $number = 1, $boolean = true)
{
    // do something with parameters
}
```

If [Sketchpad Reload](Sketchpad-Reload) is installed and running, edits you make in the back end code will immediately update in the front end UI.