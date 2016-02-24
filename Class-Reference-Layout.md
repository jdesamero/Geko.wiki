[Main](/jdesamero/Geko/wiki) → [Geko Class Reference](Geko-Class-Reference)

## Theory of Operation

(Content to come...)

## Methods

(Content to come...)

### `getScriptUrls()` Method

Some of the URLs here are registered via [`Geko_Uri::setUrl()`](Class-Reference-Uri#seturl-and-geturl-methods).

## Wordpress Deployment

**Script URL Keys:**

| Key | Value |
| --- | --- |
| `export` | `Geko_Uri::getUrl( 'geko_export' )` |
| `gmap_overlay` | `Geko_Uri::getUrl( 'geko_gmap_overlay' )` |
| `pdf` | `Geko_Uri::getUrl( 'geko_pdf' )` |
| `process` | `Geko_Uri::getUrl( 'geko_process' )` |
| `scss` | `Geko_Uri::getUrl( 'geko_scss' ),` |
| `thumb` | `Geko_Uri::getUrl( 'geko_thumb' )` |
| `upload` | `Geko_Uri::getUrl( 'geko_upload' )` |
| `styles` | `Geko_Uri::getUrl( 'geko_styles' )` |
| `ext_styles` | `Geko_Uri::getUrl( 'geko_ext_styles' )` |
| `ext_swf` | `Geko_Uri::getUrl( 'geko_ext_swf' )` |
| `curpage` | `strval( $oUrl )` |
| `template_dir` | `get_bloginfo( 'template_directory' )` |
| `plugin_dir` | `$sPluginDir` |
| `geko_core_plugin_dir` | `$sPluginDir/geko_core` |
| `url` | `Geko_Wp::getUrl()` |
| `wp_login` | `Geko_Uri::getUrl( 'wp_login' )` |
| `wp_logout` | `wp_logout_url( self::getUrl() )` |


## Standalone Deployment

**Script URL Keys:**

| Key | Value |
| --- | --- |
| `url` | `GEKO_STANDALONE_URL` |
| `curpage` | `$sCurPage` |
| `curpath` | `$sCurPath` |
| `ajax_content` | `$sAjaxContent` |
| `srv` | `Geko_Uri::getUrl( 'geko_app_srv' )` |
