# Configuring and custmizing the system

# Table of Contents

1. [Introduction](#introduction)
2. [Configuration File](#configuration-file)
3. [Configuration File Contents](#configuration-file-contents)
	1. [Name and Logo](#name-and-logo)
	2. [Assets](#assets)
	3. [Color Theme](#color-theme)
	4. [API](#api)
4. [Toggling Modules](#toggling-modules)
5. [Summary](#summary)

# Introduction

Aside from configuring a single module so it can be bootstrapped and used from within the GUI, you can also configure the GUI as a whole. You can set it up with a custom name (something else than a Liberouter GUI), different logo, custom asset locations, custom color layout or even toggle installed modules.

# Configuration File

The configuration file actually used by the GUI is located in `frontend/src/assets/config.json`. This file is generated during the bootstrapping procedure and is created based on the data present in the `modules/app.config.json`. Some extra data are added during the bootstrap, namely means for toggling the modules.

# Configuration File Contents

## Name and Logo

There are mandatory keys that in the `app.config.json`. Logo should be a path to the image, relative to `src` directory or a directory where you store assets. Name is any string.

## Authorization

By default, users are authorized by their `login` and `password`. However, it is not necessary in some environments where the user is always trusted (e.g. because of the access allowed only from private or specific networks). For these cases, variable `authorization` with the `false` value can be defined in `app.config.json`.

## Assets

This allows you to include your own asset locations to the mix. These locations will be symlinked to `frontend/src/assets`. This key is optional.

## Color Theme

Allows you to define your own color palette for the GUI. It is a optional key. Inspect default `app.config.json` for a hint of what can be changed. Values should be strings representing a hex number coded as #EXAMPLE.

## API

Mandatory key. It allows you to remap backend to different url, different port forwarding rules and proxies.

# Toggling Modules

After you install all of desired modules to the `modules` folder and bootstrap them, `frontend/src/assets/config.json` is created. Apart from the data defined in your `modules/app.config.json`, there is an extra key `modules`. Each module is identified by its name defined in its own `config.json` and has a property `enabled`. You can set it either to true or false. Setting value to false will hide the module from the GUI (it is still reachable, though).

# Summary

You can manually change any value in the `frontend/src/assets/config.json` when the GUI is deployed (it will be in a different location for production mode) and when you refresh the page with GUI in your browser, these changes will apply immediately. You can freely change the color scheme or module selection without the need to rebuild whole application.