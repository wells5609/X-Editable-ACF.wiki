# Usage

## Template Tags

Template tags are in the format `xe_{{$acf_field}}($field_name, $post_id, $options, $object);` You must supply, at a minimum, the $field_name.

* `$field_name` refers to the ACF field 'name' (the name used in get_field(), etc.)
* `$post_id` is, of course, the ID of the post you're editing. Note this will usually be a post, but can also be a term or user. In that case, _unlike ACF_, only pass the ID (integer) of the term/user and set the `$object` parameter to 'term' or 'user'.
* `$options` is an array of options where you can specify, among others: 
1. `show_label (boolean)`
2. `input_type (string)` for fields which do not inherently map to a particular input (e.g. user, taxonomy)
3. `external (boolean)` for (some) fields - displays the field values as text in an external container.
4. `values_as_ul (boolean)` if `"external"=>true`, lists the field values in an unordered list.
5. `edit_button (boolean)` if `"external"=>true`, displays an "Edit" link to edit (rather than clicking on the values to edit).
6. `data (array)` an array of "data-*" attributes to add to the element. This allows you to use any of the [X-Editable options](http://vitalets.github.io/x-editable/docs.html#editable) (general or field-specific).  