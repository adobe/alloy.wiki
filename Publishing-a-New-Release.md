1) Make sure you're on the main branch and have pulled the latest changes.
2) Run `npm ci` to ensure you have the latest dependencies.
3) Run `npm build` to build a production copy of Alloy.
4) Create a new [GitHub Release](https://github.com/adobe/alloy/releases)
5) Select the Draft a new release button available on the right.
6) Add the latest Tag version and target main. If this is a pre-release, add alpha to tag name. 
7) Upload the binaries by navigating to the `/dist/` directory and uploading the built `alloy.js` and `alloy.min.js` files.