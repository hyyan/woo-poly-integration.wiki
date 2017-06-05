Product Attributes have a Name which is translatable and a set of Terms which are optionally Translatable.
![Product Attributes](https://github.com/hyyan/woo-poly-integration/blob/master/assets/product-attributes.gif)

All Product Attribute Names are added for translation to Polylang [[Strings Translations|Strings-translations]]
![Product Attribute Title translation](https://github.com/hyyan/woo-poly-integration/blob/master/assets/strings-translations-attributes.gif)

Term translation works the same way as the screens for [[Product Categories|Product-Categories]] and Tags.

Term translation can be turned on or off for each individual Product Attribute:  attributes are added to Polylang settings page Languages, Settings, Custom post types and Taxonomies `/wp-admin/admin.php?page=mlang_settings`: here you can choose which individual attributes to translate.  For example you have have some attributes which are codes or numeric values which don't need translation, other attributes may be language strings which need to be translated. 
![Enable individual attributes for translation in Polylang Languages, Settings, Custom Post Types and Taxonomies](https://github.com/hyyan/woo-poly-integration/blob/master/assets/polylang-settings-tax.gif)

If you don't see the Product attributes here, check that Translate Attributes is enabled  in admin menu [[Settings, WooPoly, Features|Settings---Features]], (`/wp-admin/options-general.php?page=hyyan-wpi` Features tab).

![Enable Product Attribute Translation in woo-poly](https://github.com/hyyan/woo-poly-integration/blob/master/assets/woo-poly-features.gif)
