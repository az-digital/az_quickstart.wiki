**Note**: Before beginning the process of creating a release, please ensure the following has been done:

Any pull requests against the main branch for `az_quickstart`, and `az-quickstart-scaffolding`, that should also be included in a release branch, are merged.

Examples include:
Version number updates in README files like:
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/README.md?plain=1#L17
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/README.md?plain=1#L32

1. Create the new minor release branch (e.g. `2.3.x`) from `main` in both the `az-digital/az_quickstart` and `az-digital/az-quickstart-scaffolding` repos.

2. Update the [composer branch alias for `dev-main`](https://github.com/az-digital/az_quickstart/blob/2.2.8/composer.json#L110) in the `az-digital/az_quickstart` repo to be the _next_ minor release (e.g. `2.4.x-dev`).  This change needs to be made in the `main` branch _and_ all release branches (i.e. `2.0.x`, `2.1.x`, `2.2.x`, etc).

3. Update the [`az-digital/az_quickstart` composer.json requirement](https://github.com/az-digital/az-quickstart-scaffolding/blob/1aa92f696695135ce20f9b5ae96ec64f11d4e95a/composer.json#L30) in the `main` branch of the `az-digital/az_quickstart_scaffolding` repo to use new Quickstart dev-main branch alias (e.g. `~2.4`).

4. Update all default/fallback branch references in CI and local development tool config files in the new release branch of the `az-digital/az_quickstart` repo to use the new release branch (e.g. `2.3.x`).  Example references include:
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.ddev/commands/web/install#L8
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.github/workflows/security.yml#L24
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.github/workflows/security.yml#L63
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.github/workflows/create-release.yml#L52
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.lando.yml#L43
    * https://github.com/az-digital/az_quickstart/blob/2.7.x/.probo.yaml#L12

5. Update all default/fallback branch references in CI and local development tool config files in the new release branch of the `az-digital/az-quickstart-scaffolding` repo to use the new release branch (e.g. `2.3.x`).  Example references include:
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/quickstart_branch.sh#L6
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/.lando.yml#L28
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/.lando.yml#L50
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/2.7.x/.probo.yaml#L7

6. Create initial release (e.g. `2.3.0-alpha1`, `2.3.0-rc1`, `2.3.0`).

7. Ensure GitHub branch protection rules are enabled for the new release branch (e.g. `2.3.x`) for both the `az-digital/az_quickstart` and `az-digital/az-quickstart-scaffolding` repos.