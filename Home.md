# Welcome to LiberouterGUI wiki!

LiberouterGUI is a modular system which provides environment for many CESNET related GUIs (but you can also use it for your own ends). These GUIs are installed as modules with lgui being the wrapper that handles user authentification and lots of other low level stuff.

> **NOTE:** There are currently two versions of the GUI. The stable, old one is in devel/master branches and guides for this version are marked as deprecated. Updated guides are available for new version of the gui residing in the branch move-modules which introduces true modular system.

Before you start tinkering with the lgui, be sure to read and meet the [Dependency requirements](https://github.com/CESNET/liberouter-gui/wiki/Dependencies).

## Guides

If you are a developer, you will be primarily interested in the guides about creating and configuring a module, as well as lgui specific API guides. If you only want to deploy lgui with some official modules plugged in, you only need to read the deployment guide.

* [Creating a module](https://github.com/CESNET/liberouter-gui/wiki/Creating-a-new-module)
* [Configuring a module](https://github.com/CESNET/liberouter-gui/wiki/Configuring-a-module)
* [Deploying whole system](https://github.com/CESNET/liberouter-gui/wiki/Deploying-LiberouterGUI) **TOĎO**

## API Documentation
* [Authorization and roles](https://github.com/CESNET/liberouter-gui/wiki/API---Authorization)
* [Config files](https://github.com/CESNET/liberouter-gui/wiki/API---Config)
* [Exceptions](https://github.com/CESNET/liberouter-gui/wiki/API---Exceptions)

## Deprecated

These guides are obsolete and will be removed once the move-modules is merged into devel/master branches.

* [Creating a new module](https://github.com/CESNET/liberouter-gui/wiki/Creating-a-new-module-(deprecated))
* [Deploying development version](https://github.com/CESNET/liberouter-gui/wiki/Deploying-development-version-(deprecated))
* [Deploying production version](https://github.com/CESNET/liberouter-gui/wiki/Deploying-production-version-(deprecated))