If this guide is confusing, or you have additional questions after reading it and following along, be sure to ask questions in the [#azdigital-support](https://uarizona.slack.com/archives/C0SAW6H4J) Slack channel. 


## Preparing your server
Note: Quickstart 2 upstream users on Pantheon can ignore this section, as
the upstream should take care of everything that is required.

- [Database server requirements](https://www.drupal.org/docs/getting-started/system-requirements/database-server-requirements)
- PHP version should be 8.1

You can also review the following documentation for Drupal requirements:
https://www.drupal.org/docs/getting-started/system-requirements

## Preparing your site codebase

**Important:** Every site that you plan on upgrading to 2.7.x should first be
updated to use the latest 2.6.x version of Quickstart.

 Update your Quickstart project template's (AKA scaffolding template or composer project template) composer.json file,  to match the [az-quickstart-scaffolding](https://github.com/az-digital/az-quickstart-scaffolding/blob/main/composer.json)'s composer.json file

**Note:** if you aren't using any custom modules, contrib modules not included in
Quickstart, or custom patches, you can ignore this.

- Ensure all of the custom modules you are using are Drupal 10 compatible.
- Ensure all of the contrib modules you are using are Drupal 10 compatible.
- Ensure you aren't applying any Quickstart patches that conflict the 2.7
- If you are using the [entity_browser](https://www.drupal.org/project/entity_browser) drupal contrib module, for anything other than az_digital_asset_library, make sure you include it in your site specific composer.json. (it was removed from Quickstart)
- If your site already has any of the following modules installed prior to updating to 2.7 be sure to remove them from composer.json and/or codebase before updating your site to 2.7. 
- Ensure that you don't have any patches for contrib modules that conflict with
  the Drupal 10 compatible versions of them after updating.
  - `media_entity_file_replace`
  - `asset_injector`
  - `flag`

## Updating the Quickstart version.
If your site's codebase is running Quickstart 2.6.7 or later, you should be able
to run the following commands via composer in order to update Quickstart.

```
composer require "az-digital/az_quickstart: 2.7.0"
```

If that doesn't work, you should be able to update the Quickstart version by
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

## Useful resources

- [Upgrade status contrib module](https://www.drupal.org/project/upgrade_status)
  - Provides reports with information about D10 compatibility of modules in a site codebase
  - Has functionality for scanning custom modules for D10 compatibility
  - Included as a `require-dev` dependency in our [Quickstart Scaffolding](https://github.com/az-digital/az-quickstart-scaffolding) composer project template repository
- Matt Glaman's [composer-drupal-lenient](https://github.com/mglaman/composer-drupal-lenient) composer plugin
  - Provides a way to use Drupal modules that only need patches to their .info .yml files
  - **Note:** This plugin only works for `composer update` operations, not `composer install` (i.e. a `composer.lock` file must already exist) unless the plugin is installed globally


## Additional gotchas

- If you are using a custom page template you will need to update it to use the
region empty checks included in Quickstart 2.7.0
https://github.com/az-digital/az_quickstart/blob/main/themes/custom/az_barrio/templates/layout/page.html.twig#L203

- If you are using a custom menu block template, you will need to update it to use
the content['#items'] empty check.
https://github.com/az-digital/az_quickstart/pull/2500/files#diff-e5a96f60e2b415a56b5472b231ba75377f6f4d7350c49cffde2c6c1038837218R48-R52

- If you have overridden your taxonomy term view pages previously, before
updating, you will see that the Quickstart update will override that, if you
want your changes back, you can disable the Quickstart change
```
drush vdis az_taxonomy
```

Or disable it from within the admin UI.
