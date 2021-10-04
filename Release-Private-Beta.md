
## Release Alloy
1. Checkout branch in Alloy to release
1. Update library name in implementation details?
1. Install dependencies: `npm ci`
1. Increment version - first time: `npm version preminor --preid beta --no-git-tag-version`, after that: `npm version prerelease --preid beta --no-git-tag-version`
1. Add changed files and commit.
1. Build alloy.js files: `npm run build`
1. Upload them to CDN under a folder for the private beta.
   1. `sftp -oHostKeyAlgorithms=+ssh-dss -oStrictHostKeyChecking=no sshacs@dxresources.ssh.upload.akamai.com:/prod/alloy`
   1. `mkdir edge-destinations-beta`
   1. `cd edge-destinations-beta`
   1. `mkdir 2.7.0-beta.0`
   1. `cd 2.7.0-beta.0`
   1. `put ./dist/alloy.js`
   1. `put ./dist/alloy.min.js`
1. Test CDN urls
   1. [https://cdn1.adoberesources.net/alloy/edge-destinations-beta/2.7.0-beta.0/alloy.js](https://cdn1.adoberesources.net/alloy/edge-destinations-beta/2.7.0-beta.0/alloy.js)
   1. [https://cdn1.adoberesources.net/alloy/edge-destinations-beta/2.7.0-beta.0/alloy.min.js](https://cdn1.adoberesources.net/alloy/edge-destinations-beta/2.7.0-beta.0/alloy.min.js)
1. Build files for NPM package which extension will use: `npm run prepublishOnly`

## Release the Extension
1. Checkout branch in reactor-extension-alloy.
1. Run `npm ci`
1. First time only: Change @adobe/alloy "version" to "../alloy" (This assumes that alloy and reactor-extension-alloy directories are siblings).
1. First time only: Update extension.json to have a different name.
1. Increment version - first time: `npm version preminor --preid beta --no-git-tag-version`, after that: `npm version prerelease --preid beta --no-git-tag-version`
1. Add changed files and commit.
1. Package Extension: `npm run package`
1. Upload extension.
1. Release extension to private.
1. Work with Launch team to add the extension to other orgs.

## Released Names for edge-destinations-beta
1. adobe-alloy-edb: Experience Platform International
1. adobe-alloy-edb2: Luma ACxP
1. adobe-alloy-edb3: SANOMA OYJ
1. adobe-alloy-edg4: Experience Edge Early Access