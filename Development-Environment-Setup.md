In order to work with this plugin, you must have Node, Grunt, Gulp and Composer installed. 

## Environment Setup

If you're using VVV or Local by Flywheel then you most likely won't need to perform these one time steps. If not, you may need to perform the following:

* If not already install on your computer, install Node, NPM, and grunt-cli globally if not already installed.
    * [https://github.com/joyent/node/wiki/installing-node.js-via-package-manager](https://github.com/joyent/node/wiki/installing-node.js-via-package-manager)
* If not already install on your computer, install composer globally
    * [https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx)
    * If using the "El Capitan‎" OS, see notes below before Installing
* Git clone if not already cloned
    * switch to your plugins directory
    * `git clone https://github.com/WordImpress/Maps-Builder-Pro/`
* Install Gulp
    * `npm install --global gulp-cli`
    * [https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)

## Localhost

When working with Maps Builder it's useful to have a separate environment for Free vs Pro. For instance, free development would take place on `mapsbuilderfree.dev` while pro development on `mapsbuilderpro.dev`. 

* Clone the appropriate repository
    * If working on [Free](https://github.com/WordImpress/Google-Maps-Builder), clone the **Free** repository to `wp-content/plugins/google-maps-builder`
    * If working on [Pro](https://github.com/WordImpress/Maps-Builder-Pro), clone the **Pro** repository to `wp-content/plugins/google-maps-builder-pro/`
* Install node modules for Grunt and Gulp
    * Fire up terminal and `cd wp-content/plugins/` followed by the free/pro directory
    * Run `npm install`
    * On OSX you may need to use `sudo npm install`
* Run `grunt setup-dev`
    * This will run composer and pull down the Core repository 

## Special Note on OS X El Capitan‎
For some reason there is no "/usr/local/bin/" by default in OSX now.
Be sure to check if it exsists:
* `cd /usr/local/`
* `ls`
If "bin" isn't listed:
`sudo mkdir bin`

Also, you are likely to have to use `sudo` when installing Composer.