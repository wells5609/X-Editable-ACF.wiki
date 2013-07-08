In addition to the template tags, you can also use the XE field objects directly to instantiate a new XE field. You must specify the `$field_name`, `$object_id`, and `$object_name` in the constructor. For example:

    $Number = new XE_ACF_Number('my_field_name', $post->ID, false);

There are a number common methods to control the field output/behavior:

    $Number->set_option('show_label', true); // sets an option to show a label

    $Number->set_html('tag', 'div'); // sets the HTML tag to use on the element (default 'a' or 'span')

    $Number->add_data_arg('ham', 'sandwich'); // adds a data-* attribute

    $Number->add_css_class('sandwich-field'); // adds a CSS class

    $Number->add_css_class(array('sandwich-field', 'likes-ham')); // adds several CSS classes

These same methods are used to build the individual XE field classes (including any that you may create yourself).

Full list of common methods:

* `get_field($key)` - Probably not what you're thinking, this method returns the ACF Field object _value_  with the specified key - e.g. `'choices'`, `'instructions'`, etc.

* `get_html($key)` - Returns value of `$html` array with specified key.
  Possible keys include: `'text'`, `'value'`, `'tag'`; The `'css_class'` and `'data_args'` arrays are also stored in the $html variable, but there are specific methods for accessing these (read on).

* `get_option($key)` - Returns value of `$options` array with specified key.
  Keys include: `'show_label'`, `'show_external'` (booleans) and 'input_type' (string). 

* `get_data_arg($key)` - Returns value of `$html['data_args']` array with specified key.

* `set_html($name, $value)` - Sets `$html` array key `$name` to value `$value`.

* `set_option($name, $value)` - Sets `$options` array key `$name` to value `$value`.

* `add_data_arg($name, $value)` - Adds a key/value pair to the $data_args array. `$name` can be either a string or an array - if array, leave `$value` blank or set to `NULL` and pass array of key/value pairs to `$name`.

* `add_css_class($class)` - Adds a CSS class - can be a string (to add one), or an indexed array (to add several).

There are also 3 magic methods: `__get($variable)`, `__set($variable, $value)`, and `__isset($variable)`.

Some fields may have extra methods:
    
    // Only for number field:
    $Number->set_decimals(2); // set the number of decimals to use in number_format()

    // Same as: $Number->set_option('decimals', 2);
