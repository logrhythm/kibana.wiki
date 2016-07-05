### Install Dependencies

Install NodeJS
```bash
su root
curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -
yum -y install nodejs
exit #switch back to your user
```
Install Grunt
```bash
sudo npm install -g grunt-cli
sudo npm install grunt --save-dev
sudo npm install -g bower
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