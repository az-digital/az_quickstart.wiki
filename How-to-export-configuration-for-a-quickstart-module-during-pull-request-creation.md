## Context
Oftentimes we need to add configuration as code in order to create a new feature that is to be distributed in Quickstart.  

When developing for Quickstart, we use local development tools like **ddev** or **lando**.  
The Quickstart development tooling (ddev and lando configuration) comes with things like:  

- PHPUnit  
- PHPStan  
- ESLint  
- Prettier  
- Theme Debug mode  
- Drush  

You can see all of the available lando tooling simply by typing `lando` and pressing the return key within your Command Line Interface (CLI) console.

In this tutorial, we will be using **custom Drush commands** (`az-core-config-export-single` and `az-core-distribution-config`) to export configuration that we will then include in a pull request.  

First we need to download and install the Quickstart codebase, and create a new branch using an issue number.  

Then we need to turn on lando, or ddev.  

Then install Quickstart in the containers that lando or ddev provide.  

Now we can navigate around our local development site as if it is a site online.  

---

## What is configuration as code?

Tip: Generally you know that you will need to export configuration if you see a machine name setting when editing the configuration.  

<img width="1695" alt="image" src="https://github.com/az-digital/az_quickstart/assets/1023167/e10749e7-2a3e-4bbb-97a4-915b79abf27b">  
<img width="973" alt="image" src="https://github.com/az-digital/az_quickstart/assets/1023167/4ebb7527-44d1-4288-8a04-d84b91533e22">  

Other times, it isn’t clear that you are creating config, however, you should be able to deduce that something is config and will need to export it, if it is **NOT content**. One example of this is when changing entity type display settings.  

<img width="1727" alt="image" src="https://github.com/az-digital/az_quickstart/assets/1023167/6c4f63e6-7fb1-4654-be1c-af3c8e97c365">  

---

## How to export config for use in Quickstart

When developing with Quickstart, you will most often be exporting configuration **into a custom module**.  
Less often, you may be contributing changes back to the **Quickstart distribution itself**.  
Each case has a slightly different workflow.

---

### Export config into a custom Quickstart module

If you are building a **new custom Quickstart module** (for example, starting from [`azqs_module_project`](https://github.com/az-digital/azqs_module_project)), use the **single-export command** to capture the configuration you want to ship with your module:

```bash
lando drush az-core-config-export-single media.type.az_accessible_audio \
  > modules/custom/azqs_example/config/install/media.type.az_accessible_audio.yml
```

This command will:
- Print the configuration as YAML to STDOUT.  
- Remove site-specific keys (`uuid` and `_core`).  
- Allow you to redirect (`>`) the output directly into your module’s `config/install` directory.  

**Notes**
- The file name must match the config object name (e.g., `media.type.az_accessible_audio.yml`).  
- Use this workflow for any config your custom module owns (views, content types, fields, media types, etc.).  

---

### Export config back into the Quickstart distribution

If you are contributing **to the Quickstart project itself** (for example, updating config inside `az_core` or another bundled `az_` module), use the **distribution config export command**:

```bash
lando drush az-core-distribution-config
```

This command will:
- Compare active site configuration against distribution config.  
- Prompt you to update changed items into the owning module’s `config/install` directory.  
- Strip out site-specific keys (`uuid`, `_core`).  
- Apply special rules (e.g., for role permissions, metatag cleanup, or defined merge behavior).  
- Offer to export new dependencies if they are required.  

You can optionally limit it to specific modules:

```bash
lando drush az-core-distribution-config az_core,az_media
```

---

### Reviewing your changes

For new config, you can quickly see what files need to be committed:

```bash
git status
```

For existing config, you can check changes with:

```bash
git diff
```

---

## Finding hidden configuration

Sometimes you just can't figure out where the config you need is being set. The fool-proof way of figuring this out is to install all modules you need on a separate fresh install of Quickstart and export the entire site's configuration.  

Then export the config for the site you are working on with the change you need already configured and compare the two.  

Exporting an entire site's configuration can be done via the UI at:  

```
/admin/config/development/configuration/full/export
```  

…or via the command line with:  

```bash
lando drush config:export
```

On a Mac, you can compare fairly easily using the CLI, or a GUI:  

```bash
diff -rq folder1 folder2
```

Xcode comes with the **FileMerge** app, which can be used to compare directories, among other things.  