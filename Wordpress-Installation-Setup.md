[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

**Pre-requisites:** Must have an existing Wordpress deployment

1. Download the [Geko Framework repository archive](https://github.com/jdesamero/Geko/archive/master.zip) and uncompress
2. Copy `plugins/geko_core` to the plugins directory of Wordpress deployment
3. Copy one of the themes from the `theme` folder (`geko_bare_minimum`, `geko_base`, or `geko_base_with_login`)
4. Login to the Wordpress backend
5. Go to **Plugins** and activate the **Geek Oracle Core** plugin
6. Go to **Themes** and activate theme selected in step 3

**Plugins:**

The Geko Framework works in conjunction with a number of other plugins:

| Plugin | Use | Notes |
| --- | --- | --- |
| [WP-PageNavi](https://en-ca.wordpress.org/plugins/wp-pagenavi/) | Advanced paging navigation |  |
| [Geko Navigation Management](Class-Reference-Wordpress-Navigation-Management) | Custom navigation menus using `Zend_Navigation` classes | Requires **Geko Core** Plugin |
| [Advanced Custom Fields Pro](http://www.advancedcustomfields.com/pro/) | Intuitive, widgetized post custom fields |  |
| [Gravity Forms](http://www.gravityforms.com/) | Custom form builder |  |
| [Gravity Forms User Registration Add-On](http://www.gravityforms.com/add-ons/user-registration/) | For handling user registrations |  |
| [Custom Post Type UI](https://en-ca.wordpress.org/plugins/custom-post-type-ui/) | Create custom post types and taxonomies via the Wordpress back-end |  |
| [WooCommerce](http://www.woothemes.com/woocommerce/) | eCommerce Solution |  |



