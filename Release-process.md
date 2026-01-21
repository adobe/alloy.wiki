The majority of our release process is automated by the [changesets](https://github.com/changesets/changesets) tool and our [changeset-publish.yml](https://github.com/adobe/alloy/blob/main/.github/workflows/changeset-publish.yml) GitHub Actions workflow.

## What is a changeset?

A changeset is a small markdown file in the `.changeset/` directory that describes the changes in a release. It is used to generate the changelog and the version bump. There is one changeset file for each "set of changes" i.e. a pull request. Every pull request requires a changeset file (enforced by the [changeset bot](https://github.com/apps/changeset-bot)).

If your PR is a consumer-facing change and should be mentioned in the release notes, create a changeset file like this:

```bash
pnpm changeset
```

The changeset cli will prompt you for the type of change (patch/minor/major), the affected packages (`@adobe/alloy`? `@adobe/alloy-core`? `@adobe/alloy-sandbox-browser`?) and a short summary of the changes.

Then commit the changeset file and push it to your branch.

If your changes are not the kind to be mentioned in the release notes, like a testing change or a dependency update, create an empty changeset file instead.

```bash
pnpm changeset --empty
```

## I want to…

### …release an alpha version

Good news! You don't need to do anything. "alpha" prerelease mode is the default mode. When not in beta, alpha releases happen with every merge to `main`. They are published to the `alpha` and `next` npm tags.

### …release a beta version

First, you need to set the prerelease mode to `beta`.

```bash
git switch main
git switch --create 2.31.1-beta
pnpm changeset pre enter beta
git push origin 2.31.1-beta
```

Then create the PR and merge it into `main`.

This will move the publish process into "beta" mode. The version will be bumped to a number like `2.31.1-beta.1` and published to the `beta` and `next` npm tags.

"Beta" means "we have finalized the feature set for the release and are not expecting any more changes, other than fixes for bugs found." This means that only changes with an empty changeset can be merged into `main`. This is enforced by the [changeset-beta-merge-guard.yml](https://github.com/adobe/alloy/blob/main/.github/workflows/changeset-beta-merge-guard.yml) GitHub Actions workflow.

If we are already in "beta" mode, then you do not need to do any of this. Just merge the PR and it will be automatically published.

### …release a stable version

First, you need to set the prerelease mode to `stable`.

```bash
git switch main
git switch --create 2.31.1
pnpm changeset pre exit
git push origin 2.31.1
```

Then create the PR and merge it into `main`.

This will move the publish process into "stable" mode. The version will be bumped to a number like `2.31.1` and published to the `latest` npm tag.

After the PR is merged and the version is published, the publish process will automatically move back to "alpha" mode, ensuring that we are always releasing new versions.

### …edit the release notes after a changeset has been merged.

No problem! Since changeset files are just markdown files, just edit the corresponding file in the `.changeset/` directory and commit the changes. If you can't find the corresponding changeset file, i.e. it was from before the previous stable release, just edit the [`CHANGELOG.md`](https://github.com/adobe/alloy/blob/main/CHANGELOG.md) file.

## What happens when I merge a PR?

When you merge a PR into `main`, the [changeset-publish.yml](https://github.com/adobe/alloy/blob/main/.github/workflows/changeset-publish.yml) GitHub Actions workflow is triggered. Here's what happens:

1. The workflow determins the release mode (alpha/beta/stable) and the version number.

2. The workflow requests approval to publish the new version.

3. Once approved, the workflow runs `pnpm changeset version` to bump package versions and update [`CHANGELOG.md`](https://github.com/adobe/alloy/blob/main/CHANGELOG.md) files based on the pending changesets.

4. The packages are built and published to npm with the appropriate tags:
   - Alpha → `alpha` and `next` tags
   - Beta → `beta` and `next` tags
   - Stable → `latest` tag

5. Browser-related artifacts are uploaded to the CDN.

6. A GitHub Release is created with the release notes extracted from [`CHANGELOG.md`](https://github.com/adobe/alloy/blob/main/CHANGELOG.md).

7. For stable releases only, the workflow automatically re-enters alpha prerelease mode so we're ready for the next development cycle.

All of these steps are automated. The only manual step is approving the publish in the GitHub Actions UI.
