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


