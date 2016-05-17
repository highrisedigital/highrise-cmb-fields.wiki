The List Attachments field will list all the attachments for the current post.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'list_attachments' (string) (required)

### Field Specific Args
* **query** (array) WP_Query args.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'list_attachments_field', 
		'name' => 'Example List Attachments Field', 
		'type' => 'list_attachments', 
	),