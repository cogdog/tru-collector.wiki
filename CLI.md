A list of commands for Wordpress Command Line instructions.

## Theme
* Install parent theme Fukasawa https://wordpress.org/themes/fukasawa/
* install latest release of TRU Collector theme from this repo

## Plugins to install & activate
* install/activate Remove Dashboard Access plugin https://wordpress.org/plugins/remove-dashboard-access-for-non-admins/
* install/activate iOS Images Fixer plugin https://wordpress.org/plugins/ios-images-fixer/

## Suggested Plugins to install, leave for site owner to activate
* install WP-PostRatings plugin https://wordpress.org/plugins/wp-postratings/
* install WP Tiles plugin https://wordpress.org/plugins/wp-tiles/

## Content and Menus

* Import content from [demo site](http://lab.cogdogblog.com/collector/)  available in this repo https://github.com/cogdog/tru-collector/blob/master/data/tru-collector.xml
* Assign the **main** menu location to **Primary Location**

## Import and Set SPLOT Options
* Download the special options file (JSON)  https://github.com/cogdog/tru-collector/blob/master/data/splot_options.json
* install/activate Options Importer plugin https://wordpress.org/plugins/options-importer/ (note, only available as download, so it would need to be uploaded, possible?
* Under **Tools** -- **Import** under 'Options' **Run Importer**
* Select the JSON options file
* Click "Specific Options"
* Select `trucollector_options`
* Click "Import Selected Options"
* Deactivate/delete Options Importer plugin

