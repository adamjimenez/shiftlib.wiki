Inline editing can be expanded so that fields are defined within the page itself. When enabled a floating wrench icon 🔧 will appear on editable pages which can be clicked to trigger the editor.

![multipage](https://github.com/adamjimenez/shiftlib/assets/573192/a75f71be-d33e-46e8-aa53-85f245c68e03)

This is an example of a front-end catcher template, let's call it `pages.catcher.php`.

```php
<?php
$page_data = $cms->get_page();
$content = $page_data['content'];
?>

<div class="container">
	<div class="row">
		<div class="col-8">
			<div>
				<div sl-name="logo" sl-type="upload">
					<?=image($content['logo']); ?>
				</div>

				<h1>
					<div sl-name="heading" sl-type="heading">
						<?=$content['heading']; ?>
					</div>
				</h1>

				<div sl-name="copy" sl-type="editor">
					<?=$content['copy']; ?>
				</div>
			</div>
		</div>
	</div>
</div>

<?php 
load_js('shiftlib');
$cms->load_page_editor($page_data);
?>
```

The page content is stored internally in the `cms_pages` table and is accessed via `$page_data = $cms->get_page();`.
We pass this data to the page editor via: `$cms->load_page_editor($page_data);`

## sl-name

This references the parameter name which is stored in the page meta. It can take the form of a field name e.g. `heading` or can even be a nested parameter e.g. `slides[0].image`. Note that no table fields need to be created as it will all be stored in the page meta.

## sl-type

This references the field type which will determine which editor component is used. The current supported values are:

`text`

Single-line text field

`heading`

Single-line text field with formatting

`copy`

TinyMCE Rich text editor

`upload`

File upload

`block`

[Editor.js](https://editorjs.io/) block editor



