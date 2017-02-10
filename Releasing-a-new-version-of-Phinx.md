This page outlines the process involved in releasing a new version of Phinx.

We roughly follow semantic versioning but generally we perform a release for a group of commits. The PATCH version is incremented the most often, followed by MINOR.

The first MAJOR release will be 1.0.0 when the Phinx API is finalized.

The second MAJOR release 2.0.0 is also planned, but has no timeline as of now.

Releases can only be performed by project admins.

## Steps to Release a New Version
1. Checkout the `master` branch
1. Update the release version in `docs/conf.py`.
1. Update the application version in `src/Phinx/Console/PhinxApplication.php`.
1. Add to the `CHANGELOG.md`.
1. Here is a sample commit of the steps above: https://github.com/robmorgan/phinx/commit/6fd56a6e5d93f37fe40e33d90461dc5a9d9e60a1
1. Commit these changes to the current development branch and push to Github.
1. Create a tag of the development branch: `git tag -a v0.4.1 -m 'Tagging release 0.4.1'`
1. Ensure Travis CI & App Veyor are passing for the development branch.
1. Push the tag to Github `git push origin v0.4.1`.
1. Go to https://github.com/robmorgan/phinx/releases/new to draft a new release.
1. Choose the tag just released.
1. The release name should be the same as the tag. E.g: `v0.7.0`.
1. The release notes are copied from `CHANGELOG.md`.
1. Publish release.
1. The documentation is automatically generated from the `master` branch.
1. Checkout the `gh-pages` branch and update the Phinx version. There are two places in `index.html` to update. The version showed on the homepage and the Google Analytics tracking snippet. See an example commit: https://github.com/robmorgan/phinx/commit/3b50a762a71dd63caa47025e771bb7a3baa8f042
1. Push the `gh-pages` branch to Github.
1. Ensure Packagist has automatically picked up the new tag: https://packagist.org/packages/robmorgan/phinx