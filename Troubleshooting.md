_Generally Troubleshooting Advice_

## Cloning the Sandbox
### Module Not Found Error
Need to run `npm install` from the main directory when initially cloning the project



## Installing on Ubuntu:
* canvas wouldn't install for me 
* i removed and re-installed node-gyp
* then added the dependencies for canvas per: https://github.com/Automattic/node-canvas#installation (sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev
* then installed canvas separately to check: npm i canvas
* then installed the GF sandbox deps and it worked out