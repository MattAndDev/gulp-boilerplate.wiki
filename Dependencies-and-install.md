## Dependencies / Installation

### NVM + Node

Install [node version manager (nvm)](https://github.com/creationix/nvm) via cURL.

```bash
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.29.0/install.sh | bash
```

Look into the ```packge.json``` and install the required node version, you can find it under engines.

```json
engines: {
    "node": "version" 
  }
```

### Gulp

Install Gulp globally:

```
$ npm install -g gulp
```


### Setup

Once previous dependencies are met you can just ```cd gulp-boilerplate``` and run 

```
$ cd to project
$ npm install
```

This runs through all dependencies listed in `package.json` and downloads them to a `node_modules` folder in your project directory.
