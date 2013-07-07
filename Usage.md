## Template Tags

There is one template tag that works for all fields: `xe_the_field($field_type, $field_name, $post_id, $args);` You must supply, at a minimum, the $field_type and $field_name.

1. `$field_type` refers to the ACF field 'type' with the first letter of each word capitalized, separated by underscore(s). So, the "true/false" field would be 'True_False' (this is to instantiate the correct XE_ACF_* class, which are named like 'XE_ACF_True_False', 'XE_ACF_User', etc. NOTE: You can actually leave the first letter lowercase if it makes you happy.)
2. `$field_name` refers to the ACF field 'name' (the name used in ACF API functions like get_field(), etc.)
3. `$post_id` is, of course, the ID of the post you're editing. Note this will usually be a post, but can also be a term or user; in that case, _unlike ACF_, only pass the ID (integer) of the term/user and set `$args['object']` to 'term' or 'user'.
4. `$args` is an array of options where you can specify, among others: 

* `"show_label" (boolean)`: show a label before the element, using the "label" stored in ACF field object.
* `"input_type" (string)`: the input type to use (e.g. select, checkbox) for fields which do not inherently map to a particular input (e.g. user, taxonomy). Note the XE field must support the input.
* `"external" (boolean)`: for (some) fields - displays the field values as text in an external container.
* `"values_as_ul" (boolean)`: if `"external"=>true`, lists the field values in an unordered list.
* `"edit_button" (boolean)`: if `"external"=>true`, displays an "Edit" link to edit (rather than clicking on the values to edit).
* `"data" (array)`: an array of "data-*" attributes to add to the element. This allows you to use any of the [X-Editable options](http://vitalets.github.io/x-editable/docs.html#editable) (general or field-specific). Pass as an array of key/value pairs, where the key is the data-attribute name _without_ "data-" (e.g. "mode" => "inline")

### However...

All predefined XE fields (i.e. those that come in the plugin) also come with their own template tag, formatted like: `xe_{{field_type}}($field_name, $post_id, $args)`. As you can see, rather than specifying the field type as an argument, it simply becomes the function name (lowercased and prefixed with 'xe_'). 

Since these tags use the generic `xe_the_field` function, the arguments (and functionality) are the same; they just require slightly less typing.

## XE Field Objects

You can also use the XE field objects directly. 