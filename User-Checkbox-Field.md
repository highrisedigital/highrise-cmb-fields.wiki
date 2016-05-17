The User Checkbox field will provide a list of checkboxes to user objects matching the query provided. By default this will output checkboxes for all users.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'user_checkbox' (string) (required)

### Field Specific Args
* **query** (array) WP_User_Query args.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'user_checkbox_field', 
		'name' => 'Example User Checkbox Field', 
		'type' => 'user_checkbox', 
	),