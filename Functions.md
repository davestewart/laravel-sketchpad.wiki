Sketchpad has been carefully designed to create good-looking output, so comes with a range of helper functions that you can use in your Sketchpad methods:

![sketchpad-output](https://cloud.githubusercontent.com/assets/132681/25142055/7dad309e-245d-11e7-8a31-72af2dd51929.gif)

The demo controllers that ship with Sketchpad show all these functions interactively. Just install and navigate to test.

#### `p()`

Echo a paragraph tag, with optional class

```php
p('Click the button below');
```


#### `alert()`

Bootstrap info / alert div

```php
alert('The tests passed successfully!', $state);
```


#### `pr()`

print_r() passed arguments

```php
pr($data, $results);
```


#### `pd()`

print_r() and die

```php
pd($error);
```


#### `vd()`

var_dump() passed arguments

```php
vd($input);
```


#### `ls()`

List an object's **name:value** properties in a nicely formatted table

```php
ls($object);
```


#### `tb()`

List an array of objects in a nicely formatted table

```php
tb($results);
```


#### `vue()`

Loads and runs a Vue file in the UI

```php
vue('sketchpad::vue/test');
```


#### `md()`

Loads a Markdown file or string into the Sketchpad UI and have it transformed.

```php
md('sketchpad::md/docs);
```


