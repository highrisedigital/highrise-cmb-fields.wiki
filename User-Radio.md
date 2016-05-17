The Post Radio field will provide a list of radio inputs to post objects matching the post query provided. By default this will output checkboxes for all posts.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'user_radio' (string) (required)

### Field Specific Args
* **query** (array) WP_User_Query args.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'user_radio_field', 
		'name' => 'Example User Radio Field', 
		'type' => 'user_radio', 
	),