1. Update recommended version numbers in README files via a pull request against `main` (i.e. Change existing latest supported minor version to new latest supported version that you are in the process of releasing.):
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/main/README.md?plain=1#L17
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/main/README.md?plain=1#L32

2. Any pull requests against the main branch for `az_quickstart`, and `az-quickstart-scaffolding`, that should also be included in a release branch, are merged.


3. Create the new minor release branch (e.g. `2.3.x`) from `main` in both the `az-digital/az_quickstart` and `az-digital/az-quickstart-scaffolding` repos.

4. Update the [composer branch alias for `dev-main`](https://github.com/az-digital/az_quickstart/blob/2.2.8/composer.json#L110) in the `az-digital/az_quickstart` repo to be the _next_ minor release (e.g. `2.4.x-dev`).  This change needs to be made in the `main` branch _and_ all release branches (i.e. `2.0.x`, `2.1.x`, `2.2.x`, etc).

5. Update the [`az-digital/az_quickstart` composer.json requirement](https://github.com/az-digital/az-quickstart-scaffolding/blob/1aa92f696695135ce20f9b5ae96ec64f11d4e95a/composer.json#L30) in the `main` branch of the `az-digital/az_quickstart_scaffolding` repo to use new Quickstart dev-main branch alias (e.g. `~2.4`).

6. Update all default/fallback branch references in CI and local development tool config files in the new release branch of the `az-digital/az_quickstart` repo to use the new release branch (e.g. `2.3.x`).  Example references include:
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.ddev/commands/web/install#L8
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.github/workflows/security.yml#L24
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.github/workflows/security.yml#L63
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.github/workflows/create-release.yml#L52
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.lando.yml#L43
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.probo.yaml#L12

7. Update all default/fallback branch references in CI and local development tool config files in the new release branch of the `az-digital/az-quickstart-scaffolding` repo to use the new release branch (e.g. `2.3.x`).  Example references include:
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/quickstart_branch.sh#L6
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/.lando.yml#L28
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/.lando.yml#L50
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/.probo.yaml#L7

8. Create initial release (e.g. `2.3.0-alpha1`, `2.3.0-rc1`, `2.3.0`).

9. Ensure GitHub branch protection rules are enabled for the new release branch (e.g. `2.3.x`) for both the `az-digital/az_quickstart` and `az-digital/az-quickstart-scaffolding` repos.

10. In the `az-digital/az-quickstart-pantheon repository`, create a new branch for the next minor release (e.g. `2.9.0`).
> Note: this new branch serves several functions:
> 1. It allows the maintainers of the upstream to consolidate all non-essential additions.
> 2. It creates a target for our repository dispatch Github action to create pull requests against.
> 3. It streamlines the update process for site owners by enabling less frequent updates.

