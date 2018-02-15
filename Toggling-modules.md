# Introduction

You might want to test out modules, disable some when a bug occurs or otherwise manage the whole module setup of the LGUI and understandably, you don't want to bootstrap, install dependencies and rebuild whole system each time you want to do a minor change, especially in the production environment.

In the previous guides you might have noticed mention of the file initially located in the `frontend/src/assets/config.json`. This file can be used to enable/disable each loaded module separately.