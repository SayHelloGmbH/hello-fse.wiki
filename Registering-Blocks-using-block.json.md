WordPress recommends registering custom blocks by means of a block.json file. The following workflow allows multiple blocks to be registered in this way when using a Theme based on Hello FSE.

## PHP

Add a base PHP package file to e.g. _src/Blocks/CustomBlock/Block.php_ with the following content and add it to the `loadClass` call in the Theme class using `Blocks\CustomBlock\Block::class,`. (Rename `CustomBlock` as appropriate for the block.)

```php
<?php

namespace SayHello\Blocks\CustomBlock;

use WP_Block;

class Block
{
	public function run()
	{
		add_action('init', [$this, 'register']);
	}

	public function register()
	{
		register_block_type(dirname(__FILE__) . '/block.json', [
			'render_callback' => [$this, 'renderBlock']
		]);
	}

	public function renderBlock(array $attributes, string $content, WP_Block $block)
	{
		ob_start();
		?>

		<p>Hello world</p>

		<?php
		$html = ob_get_contents();
		ob_end_clean();

		return $html;
	}
}
```

## block.json

Add the `src/Blocks/CustomBlock/block.json` file. A full example of the metadata content is [here](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/).

```json
{
    "$schema": "https://schemas.wp.org/trunk/block.json",
    "apiVersion": 2,
    "name": "sht/notice",
    "title": "Notice",
    "category": "widgets",
    "icon": "star",
    "description": "",
    "keywords": ["alert", "message"],
    "version": "0.0.0",
    "textdomain": "sht",
    "attributes": {
        "align": {
            "type": "string"
        }
    },
    "supports": {
        "align": ["wide", "full"],
        "html": false
    },
    "usesContext": ["postId"],
    "editorScript": "file:./dist/scripts/edit.min.js",
    "script": "file:./dist/scripts/view.min.js",
    "editorStyle": "file:./dist/styles/edit.min.css",
    "style": "file:./dist/styles/view.min.css"
}
```