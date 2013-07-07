## Template Tags

There is one template tag that works for all fields: `xe_the_field($field_type, $field_name, $post_id, $args);` You must supply, at a minimum, the $field_type and $field_name.

1. `$field_type` refers to the XE field 'type' with the first letter of each word capitalized, separated by underscore(s). So, the "true/false" field would be 'True_False' (this is to instantiate the correct XE_ACF_* class, which are named like 'XE_ACF_True_False', 'XE_ACF_User', etc. NOTE: You can actually leave the first letter lowercase if it makes you happy.)
2. `$field_name` refers to the ACF field 'name' (the name used in ACF API functions like get_field(), etc.)
3. `$post_id` is, of course, the ID of the post you're editing. Note this will usually be a post, but can also be a term or user; in that case, _unlike ACF_, only pass the ID (integer) of the term/user and set `$args['object_name']` to 'term' or 'user'.
4. `$args` is an array of options where you can specify, among others: 

* `"show_label" (boolean)`: Show a label before the element, using the "label" stored in ACF field object.
* `"input_type" (string)`: Input type to use (e.g. select, checkbox) for fields which do not inherently map to a particular input (e.g. user, taxonomy). Note the XE field must support the input.
* `"external" (boolean)`: For (some) fields, displays the field values as text in an external container.
* `"values_as_ul" (boolean)`: If `"external"=>true`, lists the field values in an unordered list.
* `"edit_link" (boolean)`: If `"external"=>true`, displays an "Edit" link to edit the field (rather than clicking on the values to edit).
* `"data" (array)`: HTML "data-*" attributes to add to the element. This allows you to use any of the [X-Editable options](http://vitalets.github.io/x-editable/docs.html#editable) (general or field-specific). Pass as an array of key/value pairs, where the key is the data-attribute name _without_ "data-" (e.g. "mode" => "inline")
* `"object_name" (string)`: The "object" to which the editable field belongs (only required if not a post)... I quote "object" because it's not really: to edit a user, object_name = 'user'; if a term, object_name equals the term taxonomy. Now that I think about it, its actually the prefix used in ACF functions for the ID, e.g. `get_field('something', 'user_' . $user_id)` where 'user' is the 'object_name'.;

### However...

All predefined XE fields (i.e. those that come in the plugin) also come with their own template tag, formatted like: `xe_{{field_type}}($field_name, $post_id, $args)`. As you can see, rather than specifying the field type as an argument, it simply becomes the function name (lowercase and prefixed with 'xe_'). 

Since these tags use the generic `xe_the_field` function, the arguments (and functionality) are the same; they just require slightly less typing.

### Examples

**Show an ACF 'date-picker' field with a label and position the edit popover to the left:**

    xe_date('date_field_name', $post->ID, array( 
        'show_label' => true, 'data' => array('placement' => 'left') 
    ));

**OR**

    xe_the_field('Date', 'date_field_name', $post->ID, array( 
        'show_label' => true, 'data' => array('placement' => 'left') 
    ));`

**Show an ACF 'taxonomy' field with a label, values external to the element, values listed in an unordered list, with an edit link, with a custom data-* attribute, and displayed inline:** (phew)

    xe_taxonomy('my_tax_field', $post->ID, array(
	    'show_label'	=> true, 
	    'external'	=> true, 
	    'edit_link'	=> true, 
	    'values_as_ul'	=> true, 
	    'data' => array(
	    	'ham'	=> 'sandwich',
	    	'mode'	=> 'inline',
	    )
    ));

## XE Field Objects

You can also use the XE field objects directly. Instantiate a new XE field object, specifying the $field_name, $object_id, and $object_name in the constructor. For example:

    $Number = new XE_ACF_Number('my_field_name', $post->ID, false);

There are a number common methods to control the field output/behavior:

   $Number->set_option('show_label', true); // shows a label

   $Number->add_data_arg('ham', 'sandwich'); // adds a data-* attribute

   $Number->add_css_class('sandwich-field'); // adds a CSS class

   $Number->add_css_class(array('sandwich-field', 'likes-ham')); // adds several CSS classes

   $Number->set_html('tag', 'div'); // sets the HTML tag to use on the element (default 'a' or 'span')
   
   // Some fields come with extra methods:
   $Number->set_decimals(2); // set the number of decimals to use in number_format()
   // same as $Number->set_option('decimals', 2);

These same methods are used to build the individual XE field classes (including any that you may create yourself).
