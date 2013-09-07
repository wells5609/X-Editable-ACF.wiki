i.e. each field gets its own.

### Filters

**xe/external/text/type={{type}}/format={{return_format}}**

  value: `$field['value']` 

  vars: `$field`

  (string) The text displayed for a field's external value display, if field return_format is specified.


**xe/external/text/type={{type}}**

  value: `$field['value']` 
  
  vars: `$field`

  (string) The text displayed for a field's external value display, if field return_format is **not** specified.


**xe/input_type/type={{type}}**

  value: `"text"` 

  vars: `$field`
  
  (string) The X-Editable input type to use for the field, where {{type}} is the ACF Type.


**xe/html/css_class/type={{type}}**
  
  value: `array()` 

  vars: `$field`
  
  (array) Indexed array of CSS classes applied to the editable element.


**xe/element/html/text/external/type={{type}}**
  
  value: `"Edit <br>"` 

  vars: `$field`
  
  (string) The element's text to be displayed when the values are listed in an external container.

