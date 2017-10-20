Here's a simplified example which might help if your plugin needs to switch text domain.
(happens eg if system needs to send out email in user locale / order language instead of system language etc)
This is not how this plugin does it but I verified something similar to this on another plugin:

```
class myClass
{

    private $pluginlocale;

    public function __construct()
    {
        add_action('plugins_loaded', array(__CLASS__, 'load_textdomain'));
        //locale management for translations
        add_action('switch_locale', array($this, 'wcs_switch_locale'), 10, 1);
        add_filter('plugin_locale', array($this, 'wcs_correct_locale'), 100, 2);
    }

    /**
     * load translations
     */
    public static function load_textdomain()
    {
        load_plugin_textdomain('wcs-sell-coupons', false, 'wcs-sell-coupons/languages/');
    }

    /**
     * Fires when the locale is switched.
     *
     * @since 4.7.0
     *
     * @param string $locale The new locale.
     */
    public function wcs_switch_locale($locale)
    {
        $this->pluginlocale = $locale;
        $this->load_textdomain();
    }

    /**
     * Filters a plugin's locale.
     *
     * @since 3.0.0
     *
     * @param string $locale The plugin's current locale.
     * @param string $domain Text domain. Unique identifier for retrieving translated strings.
     */
    public function wcs_correct_locale($locale, $domain)
    {
        if ($this->pluginlocale) {
            return $this->pluginlocale;
        } else {
            return $locale;
        }
    }
}
```