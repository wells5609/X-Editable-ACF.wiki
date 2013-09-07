
### Field-Specific Filters

i.e. each field gets its own filter.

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


### Display Filters

#### External Value Display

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


#### Label Display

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
