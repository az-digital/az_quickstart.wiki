This page describes the steps to create the initial alpha1 pre-release for a new Quickstart minor release. Subsequent pre-releases are created using the [Steps to create patch release(s)](/az-digital/az_quickstart/wiki/Steps-to-create-patch-release(s)) instructions.

1. (optional) Update recommended version numbers in README files via a pull request against `main` (i.e. Change existing latest supported minor version to new latest supported version that you are in the process of releasing.):
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/main/README.md?plain=1#L17
    * https://github.com/az-digital/az-quickstart-scaffolding/blob/main/README.md?plain=1#L32

2. Merge any pull requests against the main branches for the `az-digital/az_quickstart` and `az-digital/az-quickstart-scaffolding` repositories that should also be included in the new minor release branch.
   - For `az_quickstart`, this may include updates for dependencies and other pull requests which should be included in both the new minor release and a patch release for the current minor version.
   - For `az-quickstart-scaffolding`, this may include updates for dependencies (especially drupal/core-composer-scaffold and drupal/core-dev) as well as updates to GitHub workflows used in the steps below.

3. Run the [Prepare repository for new minor release](/az-digital/az_quickstart/actions/workflows/prepare-for-minor-release.yml) GitHub action on the main branch, with the new minor release branch as the input (e.g., 3.3.x).

<img width="371" height="368" alt="Screenshot 2026-03-02 at 12 08 30 PM" src="https://github.com/user-attachments/assets/35509689-8bdb-4c51-85a6-9d4e6527d1d8" />

4. Merge all pull requests that were automatically created by the workflow in the previous step. These pull requests can be merged in the following order, with manual updates required as noted:
   1) az_quickstart: Prepare main branch for new minor release branch x.y.z
      - Manual updates required: Update `.github/workflows/ci.yml` to add the new minor release branch and remove any unsupported release branches.
   2) az_quickstart: Prepare repository for new minor release branch x.y.z
      - Manual updates required: Update `.github/workflows/ci.yml` to add the new minor release branch and remove any unsupported release branches. Also, change `SCAFFOLD_BRANCH` in `.tugboat/config.yml` from `main` to the new minor release branch.
   3) az-quickstart-scaffolding: Prepare repository for new minor release branch (`main` branch)
   4) az-quickstart-scaffolding: Prepare repository for new minor release branch (new minor release branch)

5. Once the CI workflow for the new minor release branch has completed successfully, run the [Create release](/az-digital/az_quickstart/actions/workflows/create-release.yml) GitHub action, setting the branch to the new minor release branch and the version to the alpha1 release for that branch. Be sure to check the "Is this a pre-release?" checkbox.

<img width="376" height="434" alt="Screenshot 2026-03-02 at 1 54 47 PM" src="https://github.com/user-attachments/assets/03bac733-2165-4565-a6d5-6190936eb7da" />

6. Edit the release notes for the new release by pasting in the release notes draft from the alpha1 release plan issue.

7. Close the release plan issue with a comment containing a link to the new release.

8. Close the release project (linked at the top of the release plan issue) by clicking on the pencil icon next to the project name, scrolling down, and then clicking on the "Close this project" button.

9. Ensure the appropriate GitHub branch protection rules are enabled for the new minor release branch for both the `az-digital/az_quickstart` and `az-digital/az-quickstart-scaffolding` repos.

10. In the `az-digital/az-quickstart-pantheon` repository, create a draft pull request for updating the Pantheon upstream to the new minor release version (if one hasn't been created already). See [Update Arizona Quickstart to 3.2.0](/az-digital/az-quickstart-pantheon/pull/399) as an example. Note that the pull request branch should have a name with the form `prepare-3.2.x` and the source branch should be `3.x` (for Quickstart 3 minor releases).

11. If the `az-digital/az-quickstart-pantheon` pull request to update the upstream has already been created, add a commit to update the upstream Quickstart version to the new alpha1 pre-release version. A new commit should be made when each new pre-release is created.

12. In the `az-digital/az-quickstart-pantheon` repository, create a new branch for the alpha1 pre-release (e.g. `3.2.0-alpha1`) with the `prepare-3.2.x` branch as the source.
    - Note: this new branch serves several functions:
      1) It allows the maintainers of the upstream to consolidate all non-essential additions.
      2) It creates a target for our repository dispatch Github action to create pull requests against.
      3) It streamlines the update process for site owners by enabling less frequent updates.