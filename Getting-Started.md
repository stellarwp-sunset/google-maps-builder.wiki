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

All Sass is in the core repository. Loading CSS is handled using the `Google_Maps_Builder_Scripts` class. In the free version, there is a class output in wp-admin on the single `google_maps` post type body tag  `maps-builder-free`. This will help with styling free-only elements such as an upsell.