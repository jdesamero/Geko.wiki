[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

Previously, the Meta system consisted of a mixture of HTML table and form elements, and PHP code to create custom fields for the admin interface. This system allows for more complex programming of fields, but also opens the programmer up to an increased potential to make errors, as the code is verbose.  For example, you need to enter the same value three separate times in this system for label, id, and name – each time opening yourself up to an opportunity to make an error.

The previous system:
```php
	protected function formFields() {
		
		$oPage = $this->getCurPage();
		
		if ( $oPage ) {
			$oParent = $oPage->getParent();
			$aImages = $oPage->getAttachments( array( 'images_only' => 1, 'orderby' => 'file_menu_order' ) );
			$aFiles = $oPage->getAttachments( array( 'non_images_only' => 1, 'orderby' => 'file_menu_order' ) );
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
			<?php elseif ( $oParent && ( 'homepage.php' == $oParent->getPageTemplate() ) ): ?>
				<tr>
					<th><label for="main_image">Main Image</label></th>
					<td><div class="image_picker">
						<?php $this->echoImagePickerItems( $aImages ); ?>
						<input type="hidden" id="main_image" name="main_image" class="imgpck_field" _member_ids="yes" />
					</div></td>
				</tr>
				<tr>
					<th><label for="link_out">Link</label></th>
					<td><input type="text" id="link_out" name="link_out" /></td>
				</tr>	
			<?php elseif ( $oPage && ( 'page_form.php' == $oPage->getPageTemplate() ) ):
				
				$aForms = new Geko_Wp_Form_Query( array(
					'showposts' => -1,
					'posts_per_page' => -1
				), FALSE );
				
				?><tr>
					<th><label for="form">Form</label></th>
					<td><select id="form" name="form">
						<option value="">- Select -</option>
						<?php echo $aForms->implode( array( '<option value="##Id##">##Title##</option>', '' ) ); ?>
					</select></td>
				</tr>
			<?php endif; ?>
			<tr>
				<th><label for="page_blurb">Page Blurb</label></th>
				<td><textarea name="page_blurb" id="page_blurb"></textarea></td>
			</tr>
		</table>
		<?php
	}
	
	//// helpers
	
	//
	public function echoImagePickerItems( $aImages ) {
		$aThumbParams = array( 'w' => 75, 'h' => 75 );
		foreach ( $aImages as $oAtt ): ?>
			<a href="<?php $oAtt->echoUrl(); ?>" title="<?php $oAtt->escechoTitle(); ?>" id="<?php $oAtt->echoId(); ?>">
				<img src="<?php $oAtt->echoTheImageUrl( $aThumbParams ); ?>" width="75" height="75" />
			</a><?php
		endforeach;
	}
```

To remedy this, the Metadata system has been reworked to reduce the amount of code that needs to be written, while at the same time making it less repetitive. 

The new system:
```php
protected function formFields() {
		
		$oPage = $this->getCurPage();
		
		if ( $oPage ) {
			$oParent = $oPage->getParent();
			$aImages = $oPage->getAttachments( array( 'images_only' => 1, 'orderby' => 'file_menu_order' ) );
			$aFiles = $oPage->getAttachments( array( 'non_images_only' => 1, 'orderby' => 'file_menu_order' ) );
		}
		
		?>
		<table class="fields"><?php
			
			if ( $oPage && ( 'homepage.php' == $oPage->getPageTemplate() ) ) {
			
				$this->fieldRow( 'Slideshow Images', 'slideshow_images', array(
					'query' => $aImages,
					'multi' => TRUE
				), 'image_picker' );
				
			} elseif ( $oParent && ( 'homepage.php' == $oParent->getPageTemplate() ) ) {
				
				$this
					->fieldRow( 'Main Image', 'main_image', array(
						'query' => $aImages
					), 'image_picker' )
					->fieldRow( 'Link', 'link_out' )
				;
				
			} elseif ( $oPage && ( 'page_form.php' == $oPage->getPageTemplate() ) ) {
				
				$aForms = new Geko_Wp_Form_Query( array(
					'showposts' => -1,
					'posts_per_page' => -1
				), FALSE );
				
				if ( count( $aForms ) > 0 ) {
					
					$this->fieldRow( 'Form', 'form', array(
						'query' => $aForms
					), 'select' );
					
				}
				
			}
			
			$this->fieldRow( 'Page Blurb', 'page_blurb', array(), 'textarea' );
			
		?></table>
		<?php
	}
```

As you can see, the new system consists entirely of PHP, with only a pair of HTML table tags wrapped around it, and thus is much shorter. All the HTML is added behind the scenes, allowing you to much more succinctly create new custom fields.

Each meta entity is declared with `$this->fieldRow();` and then passed arguments. The first argument is the name you want to give your new field (ex. 'Link'). The second argument is the value to pass to the label for, id, and name attributes (ex. `link_out`). That's it for a text field.

If you want to create image picker, a third argument of `array( 'query' => $aImages )` is required (Note: in this case, `$aImages` was declared above the meta table). A final argument of `image_picker` is needed to tell the system which kind of field to render.

To create a multi-image picker, it is the same above, except the array argument also needs to contain `'multi' => TRUE`.

Also worth nothing, is that fields can be written fluently like so:

```php
$this
    ->fieldRow( )
    ->fieldRow( )
    ->fieldRow( )
```

Creating custom meta fields for posts is identical to above. It should be noted that the post meta system is not enabled by default, and must be enabled by uncommenting 

```php
'post.meta' => TRUE,
```

in `includes/library/functions.inc.php`

## Types

The following table summarizes the available field types and available options:

| Type | Options |
| ---- | ------- |
| `text` (default) | `class` |
| `checkbox` | `class`, `value` |
| `radio` | `class`, `choices` (`array`, Deprecated: `values`), `query` (`Geko_Entity_Query`), `query_value`, `query_label` |
| `select` | `class`, `multi`, `empty_choice` (Deprecated: `default_empty_label` ), `choices` (`array`, Deprecated: `values`), `query` (`Geko_Entity_Query`), `query_value`, `query_label` |
| `textarea` | `class` |
| `image_upload` | `class`, `thumb_width`, `thumb_height` |
| `image_picker` | `class`, `multi`, `query` (`Geko_Entity_Query`) |




