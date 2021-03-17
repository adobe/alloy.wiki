## Release a production version

1. Make sure you're on the `main` branch and have pulled the latest changes.
1. Run `npm ci` to ensure you have the latest dependencies.
1. Run `npm build` to build a production version Alloy
1. Navigate to the `/prod/alloy/latest` directory to verify that `alloy.js` and `alloy.min.js` files were built.
1. 1. On GitHub, navigate to the main page of the repository.
1. 1. To the right of the list of files, click Releases or Latest release.
1. 1. Click Draft a new release.
1. 1. Type a version number for your release. Versions are based on Git tags.
1. 1. Type a title and description for the release.
1. 1. Add `alloy.js` and `alloy.min.js` files.