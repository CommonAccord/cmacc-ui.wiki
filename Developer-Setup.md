# Prerequisites

- [node.js](http://nodejs.org/): While the deployed version of the website doesn’t use node.js,
  there are a lot of development tools that leverage node.js. For example, the node.js package
  manager (`npm`, which comes with node.js), handles downloading, organizing, and managing
  javascript libraries.

 - *Installation*: To install node.js, click the “Install” button on the node.js website and then
   look at the README inside for further instructions.

# First Time Only

1. Clone this repo to your local computer.

        git clone https://github.com/CommonAccord/cmacc-ui.git

2. Globally install a few javascript libraries. You can do this from any directory.

        npm install -g bower
        npm install -g gulp

# Install UI Dependencies

You'll have to do this the first time you deploy locally, as well as any time a new javascript
library/tool is added to the project or when a version number of any javascript library is changed.

    cd $CMACC_HOME/cmacc-ui/
    npm install
    bower install

# Deploy the UI

## Option 1: For Development

Use this option during local development. Every time you save a file, the necessary gulp tasks will
be run and your browser will automatically refresh with the new changes.

    cd $CMACC_HOME/cmacc-ui/
    gulp dev
    gulp serve

The real UI is always in the `dist/` directory. Whenever you change a file, it is processed however it needs to be and then copied to the `dist/` directory. Whenever something in the `dist/` directory changes, the browser automatically refreshes.

## Option 2: For Production

When deploying in production, we want to add a few steps like minifying javascript and CSS. This
option will create a tight and speedy UI.

    cd $CMACC_HOME/cmacc-ui/
    gulp prod

The UI will be in the `dist/` directory. You can now copy the contents of `dist/` to a web server.