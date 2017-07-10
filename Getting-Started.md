## Introduction

Maps Builder is a WordPress plugin that has both free and pro versions. In the past, to fix a bug or make a change shared by both plugins you had to make your changes in 2 locations, often times by copying and pasting your code from one repo to the other. This was prone to errors, cumbersome, and time consuming.

In version 2.1+ the plugin architecture changed in such a way that it makes it possible to make changes in both versions without having to copy-and-paste your changes from one to the other. 

**The Repository**

- [Free](https://github.com/WordImpress/Google-Maps-Builder)
- [Core](https://github.com/WordImpress/Maps-Builder-Core)
- [Pro](https://github.com/WordImpress/Maps-Builder-Pro)

**How it Works** 

All code that is shared between FREE and PRO is contained within [the Core library](https://github.com/WordImpress/Maps-Builder-Core). This is kept in sync via Composer which performs a Git checkout for the core repository when you [setup for development](https://github.com/WordImpress/Google-Maps-Builder/wiki/Development-Environment-Setup).

**Where to Make Changes** 

If the bug or feature you are working on is shared functionality (both free and pro), make the change in the core repository. If it is pro-only feature make the change in the Pro repository. If it is a free-only functionality, make that change in the free repository. 

**Staying Up to Date After a Core Commit**

When a commit is made to the Core repository, the changes made will be synced when `composer update` is run from the root directory of the Free or Pro plugin.

**Staying Up to Date After a Free/Pro Commit**

When a commit is made to the Free or Pro repositories, the changes made will be synced when `git pull` is run from the root directory of the Free or Pro plugin.

## PHP
Besides the main class, any class that is shared between free and pro is declared in the core repo and extended in the plugin.

All shared views are in the Core library. Actions have been added to them for adding additional markup in free and pro. This will also facilitate add-on development.
 
**Note:** Both free and pro plugins share the same translation text domain `google-maps-builder`.

### Naming Conventions:
* Class Prefix:
   * In plugin : `Google_Maps_Builder_`
   * In core library: `Google_Maps_Builder_Core_`
* File Name Prefix:
   * In plugin : `class-gmb-`
   * In core library: `class-gmc-`

## JavaScript
Like with the PHP, shared code is in the core lib. Loading JavaScript is handled using the `Google_Maps_Builder_Scripts` class, which extends the `Google_Maps_Builder_Core_Scripts_Init` class.

An important thing to keep in mind is that `Google_Maps_Builder_Core_Scripts_Init` hooks `wp_enqueue_scripts` and `admin_enqueue_scripts` twice, providing an early and late option to enqueue scripts/styles. The reason for this is that the core JavaScript declares several functions as empty, and the pro version runs after it, using the "late" hook and overrides those methods with the real versions. The result of this is that if the core lib is running in the free version, if those "pro only" function are called, nothing happens, which is superior to an error. In the pro version, the "pro only" function is executed, which is the point.

This works because the scripts all add functions to the `MapsBuilderAdmin` and `MapsBuilder` objects.

## CSS
All of the SASS is in the core repository. Loading CSS is handled using the `Google_Maps_Builder_Scripts` class. In the free version, there is a class output in wp-admin on the single `google_maps` post type body tag  `maps-builder-free`. This will help with styling free-only elements such as an upsell.