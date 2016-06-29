### Install Dependencies

Install NVM and NodeJS
```bash
curl https://raw.githubusercontent.com/creationix/nvm/v0.25.0/install.sh | bash
source ~/.bashrc
nvm install <latest node version>
```
Install Grunt
```bash
npm install -g grunt-cli
npm install grunt --save-dev
npm install -g bower
``` 

Open ```tasks/test.js``` and comment out "licenses" in the <b>tasks</b> array
```javascript
    var tasks = [
      //'licenses',
      'jshint:source',
      'jscs:source',
      'maybe_start_kibana',
      'jade',
      'less:build',
      'simplemocha:all',
      'mocha:unit'
    ];
```

open ```package.json``` and go to line 34.  Remove "Grunt licenses" from postInstall
```javascript
  "scripts": {
    "test": "grunt test",
    "start": "node ./src/server/bin/kibana.js",
    "postinstall": "bower install",
    "precommit": "grunt lintStagedFiles"
  },
```

Install Dependencies
```bash
npm install
```

### Start Kibana in Dev Mode
```bash
grunt dev
```