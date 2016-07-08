Maps Builder consists of Free and Pro versions. In the past, to make a change in both plugins you had to make your changes in 2 locations, often times copying and pasting your code from one repo to the other. This was prone to errors, cumbersome, and time consuming.

In version 2.1+ the plugin architecture changed structures in such a way that it makes it possible to make changes in both versions without having to copy-and-paste your changes from one to the other. The plugin now consists of the following repositories:

- [Free](https://github.com/WordImpress/Google-Maps-Builder)
- [Pro](https://github.com/WordImpress/Maps-Builder-Pro)
- [Core](https://github.com/WordImpress/Maps-Builder-Core)

**How it Works ** 

All code that is shared between FREE and PRO is contained within [the Core library](https://github.com/WordImpress/Maps-Builder-Core). This is kept in sync via Composer which performs a Git checkout for the core repo when you setup for development.

**Where to Make Changes** 

If it is shared functionality (both free and pro), do it in the Core repository. If it is Pro-only do it in the Pro repository. If it is a free-only functionality, make that change in the Free repository. 

When you make a change in the Core repo, you will need to commit that change. Then the changes you made will be synced when you run composer again.

## PHP
Besides the main class, any class that is shared between Free and Pro is declared in the Core lib and extended in the plugin.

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

A super-important thing to keep in mind is that `Google_Maps_Builder_Core_Scripts_Init` hooks `wp_enqueue_scripts` and `admin_enqueue_scripts` twice, providing an early and late option to enqueue scripts/styles. The reason for this is that the core JavaScript declares several functions as empty, and the pro version runs after it, using the "late" hook and overrides those methods with the real versions. The result of this is that if the core lib is running in the free version, if those "pro only" function are called, nothing happens, which is superior to an error. In the pro version, the "pro only" function is executed, which is the point.

This works because the scripts all add functions to the `MapsBuilderAdmin` and `MapsBuilder` objects.

## CSS
All of the SASS is in the core lib! Loading CSS is handled using the `Google_Maps_Builder_Scripts` class.