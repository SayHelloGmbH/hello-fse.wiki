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

## Assets

You can either create the edit and view scripts manually, or use the following Gulp tasks. Add the styles to _src/Blocks/CustomBlock/src/edit.scss_ and _src/Blocks/CustomBlock/src/view.scss_ as appropriate. The build process will create the _dist_ folder automatically.

WordPress Core enqueues the asset files automatically: you don't need to enqueue them in your code.

### Styles

Add the following task file as _.build/gulp/task-block-styles.js_.

```javascript
import gulp from 'gulp';
import cleanCSS from 'gulp-clean-css';
import autoprefixer from 'gulp-autoprefixer';
import rename from 'gulp-rename';
const sass = require('gulp-sass')(require('sass'));

export const task = config => {
    return (
        gulp.src([`${config.blockStylesSrc}/*.scss`, `!_${config.blockStylesSrc}/*.scss`])
            .pipe(
                sass({
                    includePaths: ['./node_modules/'],
                }).on('error', sass.logError)
            )
            .pipe(autoprefixer())
            .pipe(
                rename(function (path) {
                    return {
                        dirname:
                            config.blockStylesDist.replace('./', '') +
                            path.dirname.replace('/src', '/dist'),
                        basename: path.basename,
                        extname: path.extname,
                    };
                })
            )
            .pipe(gulp.dest('./'))
            .on('error', config.errorLog)
            // minify
            .pipe(cleanCSS())
            .on('error', config.errorLog)
            .pipe(rename({ suffix: '.min' }))
            .pipe(gulp.dest('./'))
    );
};
```

* Add `blockStylesSrc` to the config object in gulpfile.babel.js with the value `./src/Blocks/**/src/**/styles`
* Add `blockStylesDist` to the config object with the value `./src/Blocks/`.

Import the task file in gulpfile.babel.js…

```javascript
import { task as taskBlockStyles } from './.build/gulp/task-block-styles';

export const block_styles = () => taskBlockStyles(config);
```

…and add it to the watch task…

```javascript
gulp.watch(`${config.blockStylesSrc}/*.{scss,css,js}`, settings, gulp.series(block_styles));
```

### Scripts

_**To follow.**_

### Build

Use `npm start` as usual.

## In a plugin

If you're implementing this code to a plugin, use the same file structure, but change the PHP namespaces as appropriate. 