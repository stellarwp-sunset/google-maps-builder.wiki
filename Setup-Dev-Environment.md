In order to works with this plugin, you must have Node, Grunt, Gulp and Composer installed. These are one time steps.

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
* Install node modules for Grunt and Gulp
    * `cd Maps-Builder-Pro`
    * `npm install`
    * On OSX you probably need to use `sudo npm install`
* Run `grunt setup-dev`

## Special Note on OS X El Capitan‎
For some reason there is no "/usr/local/bin/" by default in OSX now.
Be sure to check if it exsists:
* `cd /usr/local/`
* `ls`
If "bin" isn't listed:
`sudo mkdir bin`

Also, you are likely to have to use `sudo` when installing Composer.