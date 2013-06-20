# Usage

## Template Tags

Template tags are in the format `xe_{{$acf_field}}($field_name, $post_id, $options, $object);` You must supply, at a minimum, the $field_name.

1. `$field_name` refers to the ACF field 'name' (the name used in get_field(), etc.)
2. `$post_id` is, of course, the ID of the post you're editing. Note this will usually be a post, but can also be a term or user. In that case, _unlike ACF_, only pass the ID (integer) of the term/user and set the `$object` parameter to 'term' or 'user'.
3. `$options` is an array of options where you can specify, among others: 

* `"show_label" (boolean)`: show a label before the element, using the "label" stored in ACF field object.
* `"input_type" (string)`: for fields which do not inherently map to a particular input (e.g. user, taxonomy)
* `"external" (boolean)`: for (some) fields - displays the field values as text in an external container.
* `"values_as_ul" (boolean)`: if `"external"=>true`, lists the field values in an unordered list.
* `"edit_button" (boolean)`: if `"external"=>true`, displays an "Edit" link to edit (rather than clicking on the values to edit).
* `"data" (array)`: an array of "data-*" attributes to add to the element. This allows you to use any of the [X-Editable options](http://vitalets.github.io/x-editable/docs.html#editable) (general or field-specific). Pass as an array of key/value pairs, where the key is the data-attribute name _without "data-"_ (e.g. "mode" => "inline")
