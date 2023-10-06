1. Update recommended version numbers in README files via a pull request against `main` (i.e. Change existing latest supported minor version to new latest supported version that you are in the process of releasing.):
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/main/README.md?plain=1#L17
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/main/README.md?plain=1#L32

Possibly, just wait for the PR created in step 3.

2. Any pull requests against the main branch for `az_quickstart`, and `az-quickstart-scaffolding`, that should also be included in a release branch, are merged.

3. Run the [Prepare repository for new minor release](https://github.com/az-digital/az_quickstart/actions/workflows/prepare-for-minor-release.yml) GitHub action on the main branch, with the new release branch name as the input. Example 2.8.x

