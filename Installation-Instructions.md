Note: this guide is a rough draft, and may not be complete.

First, make sure you have Ruby, SASS, NPM, and NodeJS installed before you continue with installation.

On Fedora 20 and later, these packages can be installed by doing:

```
sudo yum install ruby nodejs npm 
gem install sass
```

You will also need to have Bower (`npm install -g bower`) and the Grunt CLI installed (please see http://gruntjs.com/getting-started)

1. Clone this repository onto your file system.
2. `cd` into the project directory.
3. Execute these commands:
```
npm install
bower install
grunt dev
```

Open the resulting `index.html` file within the `dist` folder in your favorite browser.
You're done!

TODO: Switch to Gulp build process with live reload, instead of using Grunt. It seems like the better way to go.