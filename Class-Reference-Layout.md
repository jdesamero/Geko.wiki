[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

(Content to come...)

## Methods

(Content to come...)

### `getScriptUrls()` Method

Some of the URLs here are registered via [`Geko_Uri::setUrl()`](Class-Reference-Uri#seturl-and-geturl-methods).

## Wordpress Deployment

| Class Scope | Key | Value |
| --- | --- | --- |
| `Geko_Wp_` | `export` | `Geko_Uri::getUrl( 'geko_export' )` |
| `Geko_Wp_` | `gmap_overlay` | `Geko_Uri::getUrl( 'geko_gmap_overlay' )` |
| `Geko_Wp_` | `pdf` | `Geko_Uri::getUrl( 'geko_pdf' )` |
| `Geko_Wp_` | `process` | `Geko_Uri::getUrl( 'geko_process' )` |
| `Geko_Wp_` | `scss` | `Geko_Uri::getUrl( 'geko_scss' ),` |
| `Geko_Wp_` | `thumb` | `Geko_Uri::getUrl( 'geko_thumb' )` |
| `Geko_Wp_` | `upload` | `Geko_Uri::getUrl( 'geko_upload' )` |
| `Geko_Wp_` | `styles` | `Geko_Uri::getUrl( 'geko_styles' )` |
| `Geko_Wp_` | `ext_styles` | `Geko_Uri::getUrl( 'geko_ext_styles' )` |
| `Geko_Wp_` | `ext_swf` | `Geko_Uri::getUrl( 'geko_ext_swf' )` |
| `Geko_Wp_` | `curpage` | `strval( $oUrl )` |
| `Geko_Wp_` | `template_dir` | `get_bloginfo( 'template_directory' )` |
| `Geko_Wp_` | `plugin_dir` | `$sPluginDir` |
| `Geko_Wp_` | `geko_core_plugin_dir` | `$sPluginDir/geko_core` |
| `Geko_Wp_` | `url` | `Geko_Wp::getUrl()` |
| `Geko_Wp_` | `wp_login` | `Geko_Uri::getUrl( 'wp_login' )` |
| `Geko_Wp_` | `wp_logout` | `wp_logout_url( self::getUrl() )` |


## Standalone Deployment

| Class Scope | Key | Value |
| --- | --- | --- |
| `Geko_App_` | `url` | `GEKO_STANDALONE_URL` |
| `Geko_App_` | `curpage` | `$sCurPage` |
| `Geko_App_` | `curpath` | `$sCurPath` |
| `Geko_App_` | `ajax_content` | `$sAjaxContent` |
| `Geko_App_` | `srv` | `Geko_Uri::getUrl( 'geko_app_srv' )` |
