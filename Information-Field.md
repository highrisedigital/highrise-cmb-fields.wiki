The information field allows you to simply out information for the user as HTML. There is no input associated with this field type.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'information' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example_information_field', 
		'name' => 'Example Information Field', 
		'type' => 'information',
                'info' => '<p>This is the information to display.</p>',

	),