Only Adobe employees are eligible to publish new extension versions.

1. Update release notes. Fork https://git.corp.adobe.com/AdobeDocs/experience-platform.en, add release notes to `help/edge/release-notes.md`, then create a pull request against the main fork.
1. Open the Alloy extension repository (the one you're looking at now) locally. 
1. Make sure you're on the `master` branch and have pulled the latest changes. Run `npm ci` to ensure you have the latest dependencies.
1. Version and tag Alloy by running `npm version major/minor/patch`. Whether you use `major`, `minor`, or `patch` depends on what has changed since the last release and how that matches [semantic versioning](https://semver.org/).
1. Check out the `alloy-latest-release` branch. Rebase the branch on top of the tag we just created. For example, if the new tag you just created were `v1.0.0`, you run would the command `git rebase v1.0.0`. Afterward, check out the `master` branch by running `git checkout master`. The `alloy-latest-release` branch is used by Konductor deployment pipelines for running E2E tests.
1. Running `npm version major/minor/patch` should have changed `package.json` and `package-lock.json`, committed the changes, and created a new git tag. Push these changes to Github by running `git push origin master --follow-tags --no-verify`. Go to Github and ensure you see the newly added commit and tag.
1. Deploy to Akamai....