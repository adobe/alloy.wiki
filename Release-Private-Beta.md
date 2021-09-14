
## Release Alloy
1. Checkout branch in Alloy to release
1. Change implementation details version and commit.
1. Increment version - first time: `npm version preminor --preid beta --no-git-tag-version`, after that: `npm version prerelease --preid beta --no-git-tag-version`
1. Add changed files and commit.
1. Install dependencies: `npm ci`
1. Build alloy.js files: `npm run build`
1. Upload them to CDN under a folder for the private beta

## Release the Extension
1. Build files for NPM package which extension will use: `npm run prepublishOnly`
1. Checkout branch in reactor-extension-alloy.
1. First time only: Change @adobe/alloy "version" to "../alloy" (This assumes that alloy and reactor-extension-alloy directories are siblings).
1. First time only: Update extension.json to have a different name.
1. Increment version - first time: `npm version preminor --preid beta --no-git-tag-version`, after that: `npm version prerelease --preid beta --no-git-tag-version`
1. Add changed files and commit.
1. Package Extension: `npm run package`
1. Upload extension.
1. Release extension to private.
1. Work with Launch team to add the extension to other orgs.