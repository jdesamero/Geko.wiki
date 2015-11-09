The Geko Core Plugin offers a simple and straightforward way to populate forms. This is handy for implementing content filtering systems among other things.

First, you must create a function in which to build your form so you can call it later on:

```php
<?php

// .../themes/foo/page_some_template.php

//
class Gloc_Layout_PageSomeTemplate extends Gloc_Layout
{
	
	...
	
	public function echoForm() {
	
		?>
		<form id="form" method="get" action="<?php Geko_Wp::echoUrl(); ?>/populating-a-form">
			<h4>Sample Form</h4>
			<ul>
				<li>
					<input type="text" id="textfield" name="textfield" value="" />
				</li>
				<li>
					<textarea id="textarea" name="textarea" value=""></textarea>
				</li>
				<li>
					<select id="select" name="select">
						<option value="">- Pick One -</option>
						<option value="one">One</option>
						<option value="two">Two</option>
						<option value="three">Three</option>
					</select>
				</li>
				<li>
					<input id="submit" type="submit" value="Submit" /> 
				</li>
			</ul>
		</form>
		<?php		
	}

	...
```

Next, within your echoContent() function, you need to add some code below `$oPage = $this->newPage();`

The values of the form fields that are captured when the form is submitted will be stored in an array: `$aFields = array();`

Next, you must check for values in each of your fields, and append them to the `$aFields` array:

```php
if ( $sText = $_GET[ 'textfield' ] ) {
$aFields[] = $sText;
}

if ( $sTArea = $_GET[ 'textarea' ] ) {
$aFields[] = $sTArea;
}
		
if ( $sSelect = $_GET[ 'select' ] ) {
	$aFields[] = $sSelect;
}
```

Finally, call the form where you want it to appear in the content on your page with the following code:
`<?php echo $this->pf( $this->getForm(), $_GET ); ?>`

`getForm()` refers to the `echoForm()` function created earlier. Thus, if you called your echo function `echoContactForm()` you would call `getContactForm()` when populating the form. `pf()` is a Geko method which makes the form values sticky upon submission of the form.

**A populated form:**

![A populated form](http://dev.geekoracle.com/wiki_images/Geko/form.jpg)

***

The above example was created using literal values, but this functionality can easily be extended to take dynamic values, like Categories, pulled from Wordpress with some minor differences.

For this example, we'll create a filter for posts by category using two select menus. The category structure in Wordpress is the following, with each child category having at least one post assigned to it:

```
Form Test
	Category 1
		First Child of Category 1
		Second Child of Category 1
	Category 2
		First Child of Category 2
		Second Child of Category 2
```

The echo function changes slightly in this case. Before creating the form, the fields need to be associated with their corresponding Wordpress category, and the select menus populated with their category data via use of a loop. This is done below:

**The PHP**
```php
<?php

...

public function echoFilterForm() {
	
	// set up category queries
		
	$aCatOne = $this->newCategory_Query( array(
		'parent' => Geko_Wp_Category::get_ID( 'category-one' )
	), FALSE );
		
	$aCatTwo = $this->newCategory_Query( array(
		'parent' => Geko_Wp_Category::get_ID( 'category-two' )
	), FALSE );
	
	// output form
	?>
	<form id="filter_form" method="get" action="<?php Geko_Wp::echoUrl(); ?>/populating-a-form">
		<h4>Sample Filter</h4>
		<ul>
			<li>
				<select id="category_one" name="category_one">
					<option value="">- Category 1 - </option>
					<?php foreach ( $aCatOne as $oCat ): ?>
						<option value="<?php $oCat->echoSlug(); ?>"><?php $oCat->echoTitle(); ?></option>
					<?php endforeach; ?>
				</select>
			</li>
			<li>
				<select id="category_two" name="category_two">
					<option value="">- Category 2 - </option>
					<?php foreach ( $aCatTwo as $oCat ): ?>
						<option value="<?php $oCat->echoSlug(); ?>"><?php $oCat->echoTitle(); ?></option>
					<?php endforeach; ?>
				</select>
			</li>
			<li>
				<input type="submit" name="submit_filter" value="Filter" />
			</li>
		</ul>
	</form>
	<?php 
}

...

```

The creation of the array to hold the `$_GET` data remains largely the same, but some additional functionality is appended to the end that handles which posts the filter page displays upon page load versus after the form has been submitted:

```php
<?php

...

$aParams = array(
'paged' => get_query_var( 'paged' ),
	'posts_per_page' => 5,
	'showposts' => 5,
	'orderby' => 'date',
	'order' => 'DESC'
);
		
if ( count( $aFilterFields ) > 0 ) {
	$aParams[ 'category__and' ] = Geko_Wp_Category::get_ID( $aFilterFields );
} else {
	$aParams[ 'cat' ] = Geko_Wp_Category::get_ID( 'form-test' );
}
				
$aPosts = $this->newPost_Query( $aParams, FALSE );

```

Finally, some additional PHP and HTML can be added to `echoContent()` to handle the display of filtered posts:

```php

...

<?php echo $this->pf( $this->getFilterForm(), $_GET ); ?>

<h2><?php echo $aPosts->getTotalRows(); ?> Results</h2>
						
<?php foreach ( $aPosts as $i => $oPost ):
	$aThumbParams = array( 'w' => 159, 'h' => 121 );
	$oImage = $oPost->getAttachments( array( 'file_group' => 'main_image' ) )->getOne();
?>
	<?php if ( 0 == $i ): ?>
		<div class="post-content first">
		<?php else: ?>
			<div class="post-content">
	<?php endif; ?>
								
				<h2><a href="<?php $oPost->echoUrl(); ?>" rel="bookmark"><?php $oPost->echoTitle(); ?></a></h2>
				<p><?php $oPost->echoTheExcerpt( 280 ); ?></p>
									
				<div class="fix"></div>
								
			</div>	
									
<?php endforeach; ?>-->
				
<?php $this->doLinkPages(); ?>
<?php $this->pw( '<span class="edit-link">%s</span>', $oPage->getTheEditLink() ); ?>
		</div>

```

The above PHP/HTML is completely up to you, depending on what you want to show. This is just an example.

**The filter form:**

![A posts filter page before the filter has been used](http://dev.geekoracle.com/wiki_images/Geko/filter-unfiltered.jpg)

**Filtered posts:**

![A posts filter page after it has been filtered](http://dev.geekoracle.com/wiki_images/Geko/filter-filtered.jpg)
