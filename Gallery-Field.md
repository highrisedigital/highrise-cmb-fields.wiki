The gallery field allows you to select a gallery of images. The attachment ID is saved in post meta for each images. Therefore retrieving the images from the gallery would be done using `get_post_meta` with the last arg being `false` to ensure that an array of image IDs is returned.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'gallery' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example_gallery_field', 
		'name' => 'Example Gallery Field', 
		'type' => 'gallery', 
	),