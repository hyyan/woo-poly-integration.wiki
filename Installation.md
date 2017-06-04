## Dependencies

1. **WooCommerce**: woo-poly-integration version 1 requires WooCommerce 3 or higher, it is recommended to use the [latest release version from WordPress.org](https://wordpress.org/plugins/woocommerce/).  If you are doing development or very brave you might also like to use the [WooCommerce Beta Tester plugin](https://github.com/woothemes/woocommerce-beta-tester/) or the [WooCommerce GitHub repository](https://github.com/woocommerce/woocommerce). If you must use WooCommerce2.6 please continue to use woo-poly-integration version 0.26.
    Please activate wooCommerce and run through the setup wizard or manually set the basic settings before activating the translation tool.

2. **Polylang**  please use [latest version from Wordpress.org](https://wordpress.org/plugins/polylang/) or [Polylang.Pro](https://polylang.pro/).
After activating Polylang, please complete Polylang basic configuration, woo-poly-integration can't do anything unless Polylang is configured, eg:
    1. go to Languages, Languages /wp-admin/admin.php?page=mlang and add your chosen languages 
    2. go to Languages, Settings /wp-admin/admin.php?page=mlang_settings and check the options for URL modifications


## How to install

### Standard install
In your site Admin, go to Plugins, Add New and search for Hyyan WooCommerce Polylang Integration and install it.

### Manual install

1. Download the plugin as zip archive and then upload it to your wordpress plugins folder and
extract it there.
2. Activate the plugin from your admin panel

### Composer way

1. run composer command : ``` composer require hyyan/woo-poly-integration```
