The plugin has a number of hooks, and more will be added in the future (or upon request).

All hooks begin with "xe/" followed by the variable or function to be filtered (with increasing levels of specificity). 

Where "Mustache" tags (e.g. `{{like_this}}`) are used, the text refers to an element of the field object (ACF).

## Filters

### Plugin-wide Filters

**xe/user_cap_to_edit**

  value: `'edit_posts'` vars: None

  (string) User capability required to edit. Can be any value valid in `current_user_can()`.

**xe/user_fields**

  value: `array` vars: none

  (array) Indexed array of custom XE fields (strings). The field's file name must be equal to the field string appended with `.field.php` - used in filter below.

**xe_ . $user_field . _field_path**

  value: `get_stylesheet_directory() . '/fields/' . $user_field .'.field.php'` vars: none

  (string) Path to custom XE field, where `$user_field` is the XE field name used in the filter above.

**xe/field_types/multiple_values**

  value: `$multi_value_fields` vars: None
  
  Array of field types that have multiple values. This filter is used to determine whether the function `is_single_value()` should return true or false.

### Field-Specific Filters

**xe/external/text/type={{type}}/format={{return_format}}**

  value: `$field['value']` vars: `$field`

  (string) The text displayed for a field's external value display, if field return_format is specified.

**xe/external/text/type={{type}}**

  value: `$field['value']` vars: `$field`

  (string) The text displayed for a field's external value display, if field return_format is NOT specified.

**xe/input_type/type={{type}}**

  value: `"text"` vars: `$field`
  
  (string) The X-Editable input type to use for the field, where {{type}} is the ACF Type.

**xe/html/css_class/type={{type}}**
  
  value: `array()` vars: `$field`
  
  (array) Indexed array of CSS classes applied to the editable element.

**xe/element/html/text/external/type={{type}}**
  
  value: `"Edit <br>"` vars: `$field`
  
  (string) The element's text to be displayed when the values are listed in an external container.

### Display Filters

#### External Value Display

**xe/external/wrapper/html/tag**

  value: `"div"` vars: `$field`
  
  String representing the HTML tag to be used as the wrapper for the external display of field values.

**xe/external/wrapper/html/css_class**

  value: `array('xe-values')` vars: None

  Array of CSS classes applied to the wrapper element for the external display of values.

**xe/external/ul/html/css_class**

  value: `array('xe-ul')` vars: `$field`

  Array of CSS classes applied to the UL in an external value display.

#### Label Display

**xe/label/html/tag**

  value: `"span"` vars: `$field`

  String representing the HTML tag to be used for the field label.

**xe/label/html/css_class**

  value: `array('xe-label')` vars: `$field`

**xe/label/html/text**

  value: `$field['label']` vars: `$field`

## Actions