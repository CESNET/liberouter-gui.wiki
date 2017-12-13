With every initialisation of the Liberouter GUI frontend the `assets/config.json` is loaded, parsed and used.

# Available options

Currently the config.json supports following items:
* `name` - Name of the application (default: Liberouter GUI)
* `logo` - Path to logo image (default: `assets/logo.png`)
* `api` - dictionary to hold API configuration
  * `url` - URL path to API base (default: `\libapi`)
  * `host` - hostname of the API which should be the same as hostname of frontend, otherwise CORS must be enabled
  * `port` - port of the API should be the same as port of frontend, otherwise CORS must be enabled
  * `proto`- protocol of the API (default: same as frontend)
* `assets` - assets folder config
  * `input` - input folder of assets
  * `output` - output folder for frontend assets