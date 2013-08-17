In the `functions.inc.php`, initialize the Gloc_Post_Meta and/or Gloc_Page_Meta classes

```php
<?php
...
Gloc_Post_Meta::getInstance()->init();
Gloc_Page_Meta::getInstance()->init();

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
with "slideshow_images" as a value.

```php
<?php
/*
Template Name: Homepage
*/

//
class Gloc_Layout_Template extends Gloc_Layout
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


