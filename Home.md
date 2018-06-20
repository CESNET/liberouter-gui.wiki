Liberouter GUI is a modular system which provides environment for many CESNET related GUIs (but you can also use it for your own). These GUIs are installed as modules for Liberouter GUI that handles user authentication and lots of other low-level actions such as user and session management, configuration handling and user roles.

**Before you start tinkering with the Liberouter GUI, be sure to read and meet the [dependency requirements](https://github.com/CESNET/liberouter-gui/wiki/Dependencies).**

## Guides

If you are a developer, you will be primarily interested in the guides about creating and configuring a module, as well as lgui specific API guides. If you only want to deploy lgui with some official modules plugged in, you only need to read the deployment guide.

* [Creating a module](https://github.com/CESNET/liberouter-gui/wiki/Creating-a-new-module)
* [Configuring a module](https://github.com/CESNET/liberouter-gui/wiki/Configuring-a-module)
* [Deploying whole system](https://github.com/CESNET/liberouter-gui/wiki/Deploying-LiberouterGUI)
* [Configuring and customizing the system](https://github.com/CESNET/liberouter-gui/wiki/Configuring-and-customizing-the-system)

## API Documentation
* [Authorization and roles](https://github.com/CESNET/liberouter-gui/wiki/API---Authorization)
* [API Configuration](https://github.com/CESNET/liberouter-gui/wiki/Backend-Configuration)
* [Error Reporting (Exceptions)](https://github.com/CESNET/liberouter-gui/wiki/API-Exceptions)

## Frontend Configuration
* See [Configuring and customizing the system](https://github.com/CESNET/liberouter-gui/wiki/Configuring-and-customizing-the-system) or [use a theme](https://github.com/CESNET/liberouter-gui/wiki/Themes)

## Bootstrapping
Before running any part of Liberouter GUI you must bootstrap the app running `python3 bootstrap.py` as mentioned in [Deploying whole system](https://github.com/CESNET/liberouter-gui/wiki/Deploying-LiberouterGUI). A module is identified by `*config.json` file in any folder inside `modules` with specified structure as described in [Creating a module](https://github.com/CESNET/liberouter-gui/wiki/Creating-a-new-module).

## Deprecated

These guides are obsolete and will be removed once the move-modules is merged into devel/master branches.

* [Creating a new module](https://github.com/CESNET/liberouter-gui/wiki/Creating-a-new-module-(deprecated))
* [Deploying development version](https://github.com/CESNET/liberouter-gui/wiki/Deploying-development-version-(deprecated))
* [Deploying production version](https://github.com/CESNET/liberouter-gui/wiki/Deploying-production-version-(deprecated))