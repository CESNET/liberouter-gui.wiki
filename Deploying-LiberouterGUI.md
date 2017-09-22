# Table of Contents

...

# Introduction

There are two ways how to run lgui:
1. Development version - Frontend reloads every time you edit and save a file. Backend runs a program. Loading times are a bit longer, but there's basically none extra configuration needed to start the system.
2. Production version - Frontend has to be compiled into `index.html` and minified `.js` files. Backend is executed via wsgi. Loading times for the end user are shorter, but there's quite a lot of steps to start the system.

This guide details both approaches but the first step is bootstrapping modules you want to have in lgui.
This process is the same for both approaches.