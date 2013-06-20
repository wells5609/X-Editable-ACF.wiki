# Usage

## Template Tags

Template tags are in the format `xe_{{$acf_field}}($field_name, $post_id, $options, $object);` You must supply, at a minimum, the $field_name.

* `$field_name` refers to the ACF field 'name' (the name used in get_field(), etc.)
* `$post_id` is, of course, the ID of the post you're editing. Note this will usually be a post, but can also be a term or user. In that case, _unlike ACF_, only pass the ID (integer) of the term/user and set the `$object` parameter to 'term' or 'user'.
* `$options` is an array of options where you can specify, among others: `show_label (boolean)`, `input_type (string)` (for those fields which do not inherently map to a type of field - e.g. textarea).