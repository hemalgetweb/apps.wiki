Welcome to the apps wiki!
# asdfasdf
<h2>hemal</h2>
<pre>
<code><?php
/**
 * Plugin Name: Apps Job Listing
 * Description: Apps Job Listing Is a job boarding plugin
 * Plugin URI:  https://example.com
 * Version:     1.0.0
 * Author:      getweb
 * Author URI:  https://www.getwebinc.com/portfolios/
 * Text Domain: apps-job-listing
 */

if ( ! defined( 'ABSPATH' ) ) exit; // Exit if accessed directly

define("AJL_PLUGINS_VERSION", "1.0.0");
class Apps_Job_Listing {
    private $version;
    public function __construct() {
        $this->version = AJL_PLUGINS_VERSION;
        add_action("plugins_loaded", [$this, 'apl_plugins_loaded']);
    }
    function apl_plugins_loaded() {
        load_plugin_textdomain("apps-job-listing", false, __FILE__."/languages");
    }
}
</code></pre>