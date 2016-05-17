The Post Checkbox field will provide a list of checkboxes to post objects matching the post query provided. By default this will output checkboxes for all posts.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'post_checkbox' (string) (required)

### Field Specific Args
* **query** (array) WP_Query args.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'post_checkbox_field', 
		'name' => 'Example Post Checkbox Field', 
		'type' => 'post_checkbox', 
	),