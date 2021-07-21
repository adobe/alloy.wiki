## Release a production version

1. Make sure you're on the `main` branch and have pulled the latest changes.
1. Run `npm ci` to ensure you have the latest dependencies.
1. Run `npm run build` to build a production version Alloy
1. Navigate to the `/prod/alloy/latest` directory to verify that `alloy.js` and `alloy.min.js` files were built.
1. On GitHub, navigate to the main page of the repository.
* To the right of the list of files, click Releases or Latest release.
* Click Draft a new release.
* Type a version number for your release. Versions are based on Git tags.
* Type a title and description for the release.
* Add `alloy.js` and `alloy.min.js` files.