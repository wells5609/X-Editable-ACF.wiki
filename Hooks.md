The plugin has a number of hooks, and more will be added in the future (or upon request).

All hooks (except for one) begin with "xe/".

Where brackets around text are used (e.g. `{like_this}`), the text refers to an element of the (ACF) field object. Where brackets around variables are used (e.g. `{$like_this}`), the variable refers to a class property or function parameter.

## Plugin-wide Filters

i.e. one value throughout the plug-in.

**xe/edit_cap**

  value: `'edit_posts'` 
  
  vars: None

  (string) User capability required to edit. Can be any value valid in `current_user_can()`.


**xe/user_fields**

  value: `array` 
  
  vars: none

  (array) Indexed array of custom XE field strings. The corresponding field's file name must be equal to this string appended with `.php` - used in `xe_{$user_field}_field_path` filter.


**xe/user_field_path**

  value: `get_stylesheet_directory() . '/fields/'`

  vars: none

  (string) Default directory path to user fields. Can be overridden for specific fields using filter below.


**xe_ . $user_field . _field_path**

  value: `{value returned from xe/user_field_path} . $user_field .'.php'` 

  vars: none

  (string) Path to custom XE field, where `$user_field` is the XE field name used in the filter above.


**xe/autoload_path**
 
  value: `X_EDITABLE_PATH . 'fields'`

  vars: $class


## Display Filters

### External Value Display

**xe/external/wrapper/html/tag**

  value: `"div"` 

  vars: `$field`
  
  String representing the HTML tag to be used as the wrapper for the external display of field values.


**xe/external/wrapper/html/attributes**

  value: `array('class' => array('x-editable', 'xe-values'))` 

  vars: None

  Array of attributes added to the wrapper element for the external display of values.


**xe/external/ul/html/css_class**

  value: `array('xe-ul')` 

  vars: `$field`

  Array of CSS classes applied to the UL in an external value display.


### Label Display

**xe/label/html/tag**

  value: `"span"` 

  vars: `$field`

  String representing the HTML tag to be used for the field label.


**xe/label/html/css_class**

  value: `array('xe-label')` 

  vars: `$field`


**xe/label/html/text**

  value: `$field['label']` 

  vars: `$field`
