## Table of contents
1. [Introduction](#introduction)
2. [Base module structure](#base-module-structure)
3. [Working minimum](#working-minimum-source-codes)
    1. [Frontend - core module file](#frontend---core-module-file)
    2. [Frontend - core component files](#frontend---core-component-files)
    3. [Backend - core files](#backend---core-files)

## Introduction

move-modules branch is intended to make module development easier and less decetralised. At this time it is still under heavy development, so expect (and report!) bugs.

Unlike the former approach, now the all of your code will be buried within modules folder of the root of the project. For the needs of this guide, we'll develop a module called Example. When we'll be ready to deploy the module, we'll run the `bootstrap.py` script from the root of the project which will symlink parts of our module to the correct locations, it will register our module to the angular app and it also merges dependencies of all modules you are using for the project.

## Base module structure

Go to `modules` folder and create a new folder called `example`. This folder will contain **all** data relevant to our module. There always **has to be** a folder containing all Typescript/HTML/CSS sources. Name is up to you, but I prefer to call it `frontend` as it is how lgui call it now. Optionally, you might want to have some serverside scripts retrieving data. This guide certainly has and so we'll create a folder `backend`. Once again, the name is up to you, I am just using the lgui standard. I will also create a `deps` folder, just to make the file system cleaner. As a last thing before the initial setup is done is creation of `config.json` file. This file is required by the `bootstrap.py` and contains all path and configuration options. For the moment, edit the file to contain this:

```json
{
    "module": {
        "file": "null",
        "class": "null",
        "frontend": "frontend",
        "backend": "backend"
    }
}
```

As you might figured from `modules/example_config.json`, both `frontend` and `backend` keys are paths to their respective folders. We'll take care of the null values later.

## Working minimum source codes

### Frontend - core module file

Now we'll create the root of the angular module. Create a new file `example.module.ts` inside of `frontend` folder. The content of this file is a copypaste of the following:
```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Routes, RouterModule} from '@angular/router';
import { FormsModule } from '@angular/forms';

import { NgbModule } from '@ng-bootstrap/ng-bootstrap';

import { AuthGuard } from 'app/utils/auth.guard';
import { SafePipe, SafePipeModule } from 'app/utils/safe.pipe';

import { ExampleComponent } from './example.component';

const routes: Routes = [{
    path: 'example',
    component: ExampleComponent,
    canActivate: [AuthGuard],
    data: {
        role: 10,
        name: 'Example',
        description: 'dsc',
        icon: 'fa-internet-explorer',
    },
    children: []
}]

@NgModule({
    imports: [
        CommonModule,
        FormsModule,
        SafePipeModule,
        RouterModule.forChild(routes),
        NgbModule,
    ],
    declarations: [
        ExampleComponent
    ],
    providers: [
        SafePipe
    ]
})
export class ExampleModule {}
```

All you need to do within this file is edit the routes variable. Path will specify url used to access
your module within gui, name and description speaks for itself, it is what you see on the main screen.
Icon is whatever image you want for your module, search Font Awesome for appropriate icon.

> **Angular naming conventions:** for class names, use camel toe notation with first letter in uppercase (ex.: MyGreatModule). If you name a file after your class, always use lowercase and separate words with dashes (ex.: my-great-module).

### Frontend - core component files

My previous [guide](https://github.com/CESNET/liberouter-gui/wiki/Creating-a-new-module) used `angular-cli` for generating following files:

```
example.component.html
example.component.scss
example.component.specs
example.component.ts
```

The command used for that is:

```
ng g component example
```

Unfortunately, this cannot be used as it will result in error. We are working on a solution, but so far you have to create these files for yourself. The easiest solution is to copy these files from security-cloud or nerd or ftas module and rewrite all the names to `example` (respecting angular naming conventions).

### Backend - core files

Python backend uses Flask for all the network related stuff. If you don't know how Flask works, google some tutorials, but here comes super simple explanation:

You register URL routes that should be recognized by the Flask server and define set of HTTP methods that should be supported for that routes. You also define which of **your own** python methods will be executed when somebody requests that route with the correct HTTP method. In the end, your python method **must** create a response, either ApiException (lgui specific) or some relevant data for your application (use JSON objects).

There are two core files for the backend part - `__init__.py` which contains route registration and `base.py` which contains all methods that can be executed by visiting the routes.