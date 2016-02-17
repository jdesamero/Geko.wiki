[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Theme Development](Wordpress-Theme-Development)

In the `functions.inc.php`, initialize the Gloc_Post_Meta and/or Gloc_Page_Meta classes

```php
<?php
...
$oBoot->config( array(

    'page.meta' => TRUE,
    'post.meta' => TRUE

) )->init()->run();
```

## Page Meta

```php
<?php

class Gloc_Page_Meta extends Geko_Wp_Page_Meta
{
	...
	
	//
	protected function formFields() {
		
		if ( $oPage = $this->getCurPage() ) {
			$aImages = $oPage->getAttachments( array( 'images_only' => 1 ) );
		}
		
		?>
		<table class="fields">
			<?php if ( $oPage && ( 'homepage.php' == $oPage->getPageTemplate() ) ): ?>
				<tr>
					<th><label for="slideshow_images">Slideshow Images</label></th>
					<td><div class="image_picker multi">
						<?php $this->echoImagePickerItems( $aImages ); ?>
						<input type="hidden" id="slideshow_images" name="slideshow_images" class="imgpck_field" _member_ids="yes" />
					</div></td>
				</tr>
			<?php endif; ?>
		</table>
		<?php
	}

}

```

The example above creates an multiple image picker on the Wordpress edit screen for `homepage.php`. The 
`id` attribute (which happens to be "slideshow_images") is used in the template to access the picked 
images. When using the `getAttachments()` method on the page entity object, supply a `file_group` parameter 
with "slideshow_images" as a value. In the example below, the images are used in a hypothetical slideshow.

```php
<?php
/*
Template Name: Homepage
*/

// for homepage.php
class Gloc_Layout_Homepage extends Gloc_Layout
{
	...

	//
	public function echoContent() {		
		
		$oPage = $this->newPage();
		
		//
		$aAtts = $oPage->getAttachments( array(
			'file_group' => 'slideshow_images',
			'orderby' => 'file_menu_order'
		) );

		?>
		...
		<div class="gallery">
			<!-- iterate through multiple images -->
			<?php foreach ( $aAtts as $oAtt ): ?>
				...
				<img class="slide_image" src="<?php $oAtt->echoUrl(); ?>" />
				...
			<?php endforeach; ?>
		</div>
		...
		<?php
		
	}
	
}

```

You can create multiple image picker instances in `Gloc_Page_Meta`, allowing you to configure the use 
of images in your template however you see fit.

## Post Meta

```php
<?php

class Gloc_Post_Meta extends Geko_Wp_Post_Meta
{
	...
	
	//
	protected function formFields() {
		
		if ( $oPost = $this->getCurPost() ) {
			$aImages = $oPost->getAttachments( array( 'images_only' => 1, 'orderby' => 'file_menu_order' ) );
		}
		
		?>
		<table class="fields">
			<?php if ( $oPost && $oPost->inCategory( 'news' ) ): ?>
				<tr>
					<th><label for="main_image">Main Image</label></th>
					<td><div class="image_picker">
						<?php $this->echoImagePickerItems( $aImages ); ?>
						<input type="hidden" id="main_image" name="main_image" class="imgpck_field" />
					</div></td>
				</tr>
			<?php endif; ?>
		</table>
		<?php
		
	}
	
}

```

The example above creates a single image picker, with "main_image" as the `id` value. The picker is only 
present when the post is set to the "news" category. It can now be accessed in the Wordpress theme template 
(`category.php` in the example below), when using the `getAttachments()` method on the post item.

In the example below, the images are thumbnails beside the post excerpts. The image will only be present 
if there is one specified.

```php
<?php

// this is category.php
class Gloc_Layout_Category extends Gloc_Layout
{
	...

	//
	public function echoContent() {
		
		$oCat = $this->newCategory();
		$aPosts = $this->newPost_Query();
		
		?>
		...
		<?php foreach ( $aPosts as $oPost ):
			
			//
			$oImg = $oPost->getAttachments( array(
				'file_group' => 'main_image'
			) )->getOne();
			
			?><div id="post-<?php $oPost->echoId(); ?>" class="<?php echo $this->applyPostClass(''); ?>">
				<div class="entry-content">
					<h2><a href="<?php $oPost->echoUrl(); ?>"><?php $oPost->echoTitle(); ?></a></h2>
					<p><?php $oPost->echoDateCreated(); ?> - <?php $oPost->echoTimeCreated(); ?></p>
					<p>
						<?php if ( $oImg->isValid() ): ?>
							<img src="<?php $oImg->echoTheImageUrl( array( 'w' => 200, 'h' => 125 ) ); ?>" class="main_image" />
						<?php endif; ?>
						<?php $oPost->echoTheExcerpt( 600 ); ?>
					</p>
					...
				</div>
			</div>
		<?php endforeach; ?>
		...		
		<?php
	}

}

```
