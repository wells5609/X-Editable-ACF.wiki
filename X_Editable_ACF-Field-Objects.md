In addition to the template tags, you can also use the X_Editable field objects directly to instantiate a new X-Editable field. You **must** specify the `$field_name` and `$object_id` (e.g. post ID) in the constructor. You can optionally pass an array of options as the 3rd parameter. For example:

    $Number = new X_Editable_ACF_Number('my_field_name', $post->ID);

All X_Editable_ACF field objects extend `X_Editable_ACF_Field` (which extends `X_Editable_Meta`).

There are a number common methods to control the field output/behavior:

    $Number->setOption('show_label', true); // sets an option to show a label

    $Number->setHtml('tag', 'div'); // sets the HTML tag to use on the element (default 'a' or 'span')

    $Number->addDataArg('ham', 'sandwich'); // adds a data-* attribute

    $Number->addCssClass('sandwich-field'); // adds a CSS class

    $Number->addCssClass(array('sandwich-field', 'likes-ham')); // adds several CSS classes

These same methods are used to build the individual XE field classes (including any that you may create yourself).

(Almost) full list of common methods:

* `getMeta($key)` - Returns $meta[$key] - e.g. 'value', 'name', etc.

* `getHtml($key)` - Returns value of `$html` array with specified key.
  Possible keys include: `'text'`, `'value'`, `'tag'`; The `'css_class'` and `'data_args'` arrays are also stored in the $html variable, but there are specific methods for accessing these (read on).

* `getOption($key)` - Returns value of `$options` array with specified key.
  Keys include: `'show_label'`, `'show_external'` (booleans) and 'input_type' (string). 

* `getDataArg($key)` - Returns value of `$html['data_args']` array with specified key.

* `setHtml($name, $value)` - Sets `$html` array key `$name` to value `$value`.

* `setOption($name, $value)` - Sets `$options` array key `$name` to value `$value`.

* `addDataArg($name, $value)` - Adds a key/value pair to the $data_args array. `$name` can be either a string or an array - if array, leave `$value` blank or set to `NULL` and pass array of key/value pairs to `$name`.

* `addCssClass($class)` - Adds a CSS class - can be a string (to add one), or an indexed array (to add several).

Some fields may have extra methods:
    
    // For number field:
    $Number->set_decimals(2); // set the number of decimals to use in number_format()

    // Same as: $Number->setOption('decimals', 2);
