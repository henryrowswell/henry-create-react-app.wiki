Welcome to the henry-create-react-app wiki!

# How it works (at the moment)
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

### Some nice little things it does:
* checks the project name conforms to npm standards, and isn't the same as one of the dependencies
* checks that it's safe to create a project in that directory (i.e it's not overwriting anything else)

### Things `create-react-app` can do that mine doesn't do:
* support yarn
* check versions (on anything)

### Next steps:
* write scripts that start up a web server (and automatically rerun webpack) for you