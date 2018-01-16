Welcome to the henry-create-react-app wiki!

## How it works (at the moment)
Inside `package.json` we have this:
```
{
    "name": "henry-create-react-app",
    "version": "1.0.0",
    "bin": {
	    "henry-create-react-app": "index.js"
    }
}
```
The `bin` key is what defines the command `henry-create-react-app`, which runs `index.js`.
Currently the only thing in `index.js` is `require('./createReactApp')`, so it's redundant, we could just have `henry-create-react-app` run `createReactApp.js` directly. The reason I have index.js is simply because I was mirroring the structure of `create-react-app`.

Everything happens in `createReactApp.js`. It takes in a project name as an argument, creates a `package.json` file in a folder with the project name, and installs dependencies. It's currently hardcoded to install dependencies by simply running the command `npm install -s react react-dom redux`.

## Template Files
These files are copied into the newly created react apps to get a jumpstart on development.

**`main.js`**
* entry point of the app, sets up redux and renders the app

**`App.js`**
* base react app component

**`index.html`**
* basic html frame to hold the app

**`webpack.config.js`**
* config file for webpack, specifies entry point (main.js), output filename (bundle.js), and loaders (babel-loader)

**`.babelrc`**
* config file for babel, defines presets

**`.gitignore`**
* provides default git ignore for the project (which has a git repo initialized in it automatically)

## Some nice little things it does:
* checks the project name conforms to npm standards, and isn't the same as one of the dependencies
* checks that it's safe to create a project in that directory (i.e it's not overwriting anything else)

## Things `create-react-app` can do that mine doesn't do:
* support yarn
* check versions (on anything)

## Next steps:
* write scripts that start up a web server (and automatically rerun webpack) for you