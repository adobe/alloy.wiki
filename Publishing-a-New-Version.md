Only Adobe employees are eligible to publish new extension versions.

1. Fork https://git.corp.adobe.com/AdobeDocs/experience-platform.en if you haven't already, add release notes to `help/edge/release-notes.md` (usually determined by looking through merged pull requests and commits), then create a pull request against the main fork.
1. Open the Alloy extension repository (the one you're looking at now) locally. 
1. Make sure you're on the `main` branch and have pulled the latest changes.
1. Run `npm ci` to ensure you have the latest dependencies.
1. Version and tag Alloy by running `npm version major/minor/patch`. Whether you use `major`, `minor`, or `patch` depends on what has changed since the last release and how that matches [semantic versioning](https://semver.org/).
1. Running `npm version major/minor/patch` should have changed `package.json` and `package-lock.json`, committed the changes, and created a new git tag. Push these changes to Github by running `git push origin main --follow-tags --no-verify`. Go to Github and ensure you see the newly added commit and tag.
1. Check out the `alloy-latest-release` branch. Rebase the branch on top of the tag we just created. For example, if the new tag you just created were `v1.0.0`, you run would the command `git rebase v1.0.0`.
1. Push the `alloy-latest-release` branch changes to Github (`git push origin alloy-latest-release`). The `alloy-latest-release` branch is used by Konductor deployment pipelines for running E2E tests.
1. Obtain Akamai NetStorage Upload capabilities by sending a request to Jeffrey Walter or Joel Stachowicz and include your public RSA key. This is normally found in `~/.ssh/id_rsa.pub`. If you don't have a key, you'll need to generate one by running `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`.
1. Ensure release notes have been merged and published before continuing to the next step.
1. With an SFTP client like [Filezilla](https://filezilla-project.org/) or the `sftp` terminal command, we will connect by using `dxresources.ssh.upload.akamai.com` as the host, `sshacs` as the user, and then your private key file.
1. Once connected, navigate to the `/prod/alloy` directory, create a new directory with a name corresponding to the version being published (e.g., `2.3.0`), then uploading the built `alloy.js` and `alloy.min.js` files to the new directory.
1. Navigate to the `/prod/alloy/latest` directory and upload the built `alloy.js` and `alloy.min.js` files to that directory as well.

Congratulations! You've published a new version. Now, be sure to [release a new version of the Launch extension](https://github.com/adobe/reactor-extension-alloy/wiki/Publishing-a-New-Version).