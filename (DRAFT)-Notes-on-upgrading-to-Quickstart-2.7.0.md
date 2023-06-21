If this guide is confusing, or you have additional questions after reading it and following along, be sure to ask questions in the [#azdigital-support](https://uarizona.slack.com/archives/C0SAW6H4J) Slack channel. 


## Preparing your server
Note: Quickstart 2 upstream users on Pantheon can ignore this section, as
the upstream should take care of everything that is required.

- [Database server requirements](https://www.drupal.org/docs/getting-started/system-requirements/database-server-requirements)
- PHP version should be 8.1

You can also review the following documentation for Drupal requirements:
https://www.drupal.org/docs/getting-started/system-requirements

## Preparing your site codebase

Important: Every site that you plan on upgrading to 2.7.x should first be
updated to use the latest 2.6.x version of Quickstart.
 Update your Quickstart project template's (AKA scaffolding template or composer project template) composer.json file,  to match[az-quickstart-scaffolding](https://github.com/az-digital/az-quickstart-scaffolding))'s composer.json file
- https://github.com/az-digital/az-quickstart-scaffolding/commit/43ef78d5b0d106a18dfe3a5571ee55c40e00f16a#diff-d2ab9925cad7eac58e0ff4cc0d251a937ecf49e4b6bf57f8b95aab76648a9d34

**Note:** if you aren't using any custom modules, contrib modules not included in
Quickstart, or custom patches, you can ignore this.

- Ensure all of the custom modules you are using are Drupal 10 compatible.
- Ensure all of the contrib modules you are using are Drupal 10 compatible.
- Ensure you aren't applying any quickstart patches that conflict the 2.7
- If you are using the entity_browser drupal contrib module, for anything other than az_digital_asset_library, make sure you include it in your site specific composer.json. (it was removed from Quickstart)
- If your site already has any of the following modules installed prior to updating to 2.7 be sure to remove them from composer.json and/or codebase before updating your site to 2.7. 
- Ensure that you don't have any patches for contrib modules that conflict with
  the Drupal 10 compatible versions of them after updating.

## Updating the Quickstart version.
If your site's codebase is running Quickstart 2.6.7 or later, you should be able
to run the following commands via composer in order to update quickstart.

```
composer require "az-digital/az_quickstart: 2.7.0"
```

If that doesn't work, you should be able to update the quickstart version by
editing your composer.json file to use the `2.7.0` version of
az-digital/az_quickstart.

After that is done, simply run
```
compser update -W
```


## Running updates after updating the Quickstart version.

Note: Quickstart 2 upstream users on Pantheon can ignore the rest of this, as
the upstream should take care of everything that is required.

Swapping out the codebase:

Run these commands in the following order to ensure everything updates correctly
```
drush cr
drush updb -y
drush -y state:set config_sync.update_mode 1 --input-format=integer
drush cd-update -y
drush -y az-core-config-add-permissions
```

## Additional gotchas

- If you are using a custom page template you will need to update it to use the
region empty checks included in QS 2.7.0
https://github.com/az-digital/az_quickstart/blob/main/themes/custom/az_barrio/templates/layout/page.html.twig#L203

- If you are using a custom menu block template, you will need to update it to use
the content['#items'] empty check.
https://github.com/az-digital/az_quickstart/pull/2500/files#diff-e5a96f60e2b415a56b5472b231ba75377f6f4d7350c49cffde2c6c1038837218R48-R52

- If you have overridden your taxonomy term view pages previously, before
updating, you will see that the quickstart update will override that, if you
want your changes back, you can disable the quickstart change
```
drush vdis az_taxonomy
```

Or disable it from within the admin UI.



