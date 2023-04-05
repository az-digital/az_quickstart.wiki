Because managing a custom module by itself unlocks a lot of great things.

<p>My team wanted to build custom Drupal modules in a collaborative way, with an approval workflow, an issue queue, and a git workflow with inline code comments.</p>

<h3>Requirements for our workflow:</h3>

<ul>
	<li>Private module repository.</li>
	<li>Github, GitLab, or Bitbucket workflows, approval processes, and code collaboration tools.</li>
	<li>Ability to pull our separately maintained and tracked modules into our Quickstart 2 Drupal site via Composer on Pantheon.</li>
</ul>

<div class="callout callout-bloom">
<p><strong>Note:</strong> For all custom code, never modify the Quickstart 2 installation profile, Drupal core, or contrib modules, instead, <a href="https://www.drupal.org/docs/creating-modules">create a new custom module</a>.</p>
</div>

<div class="callout callout-bloom">
<p><strong>Note:</strong> If you must modify the Quickstart 2 codebase, it is recommended that a <a href="https://github.com/cweagans/composer-patches">composer patching workflow</a> is used. <a href="https://github.com/az-digital/az_quickstart/blob/main/composer.json#L36">Quickstart 2 has this capability</a> built-in.</p>
</div>

<h3>How to create a custom module for use in this workflow.</h3>

<p>First, you need a <a href="https://docs.github.com/en/organizations">github organization</a>, and an individual user account within that organization.</p>

<p>Under your organization’s Github namespace, create a new repository with the same name as your custom module.&nbsp;<br />
The name of the custom module must be unique and use underscores in the repository name.<br />
For example: If my github organization is az-digital and my module name is az_module_name, my module's Github namespace is az-digital/az_module_name.</p>

<p>Files required and suggested to enable the module in your Quickstart 2 site are as follows</p>

<ul>
	<li>az_module_name.info.yml</li>
	<li>composer.json</li>
	<li>README.md</li>
</ul>

<p>An example module can be found here:&nbsp;https://github.com/az-digital/azqs_module_project</p>

<p>Your new module's composer.json file should look <a href="https://github.com/az-digital/azqs_module_project/blob/main/composer.json">similar to this one</a>.</p>

<ul>
	<li>The type key should be drupal-custom-module.</li>
	<li>The name key should be your module's namespace on github.</li>
	<li>The description key should describe what your module is for.</li>
	<li>The require key defines composer dependencies.</li>
</ul>

<p>Your new module's az_module_name.info.yml file should look <a href="https://github.com/az-digital/azqs_module_project/blob/main/azqs_module_project.info.yml">similar to this one</a>.</p>

<ul>
	<li>The name key should be the human readable module name</li>
	<li>The description key should be a short description of what the module is for.</li>
	<li>The type key should be&nbsp;module</li>
	<li>The&nbsp;core_version_requirement key should denote which versions of drupal your module is compatible with.</li>
	<li>The&nbsp;package key can be used to add your module to a group.</li>
</ul>

<p>In the end you should have a directory tree like this.<br />
<br />
az_module_name (folder)</p>

<ul>
	<li>az_module_name.info.yml&nbsp;</li>
	<li>composer.json</li>
	<li>README.md</li>
</ul>

<p><br />
Now that you have a barebones Drupal module that doesn't do anything and is hosted in your organizations Github namespace, you can move on to integrating your Github workflow with your Pantheon workflow.</p>

<h4>In Github</h4>

<p><strong>Step one:</strong> Create a <a href="https://docs.github.com/en/developers/overview/managing-deploy-keys#machine-users">machine user in Github</a>&nbsp;(machine users are just regular Github users, purposefully created to not be used by humans, basically it is a shared account, and should use a shared department netid).&nbsp;Or use an existing machine user that has read access to your new repository.<br />
<strong>Step two:&nbsp;</strong>Add the new machine user as a collaborator to your new module repo.<br />
<strong>Step three</strong>: <a href="https://github.com/settings/tokens">Create a Personal Access Token</a> in your machine user’s account, and add the&nbsp;repo&nbsp;scope. (This only needs to be done once per machine user).<br />
Make sure to give it a good name, and copy the token somewhere that you can access it in the next step.</p>

<h4>In Pantheon</h4>

<p><strong>Step four</strong>: In your local copy of your pantheon site, or via SFTP in the root directory that contains your SITE SPECIFIC composer.json<br />
Add a file called auth.json, that has the following in it:</p>

<p>{ "http-basic": { "github.com": { "username": "your-machine-user-name", "password": "ghp_your-machine-user-token" } } }</p>

<p><strong>Step five</strong>: In your pantheon site specific composer.json file:<br />
Add the following to the REPOSITORIES section:</p>

<p>"repositories": [ { "type": "vcs", "url": "git@github.com:az-digital/az_module_name.git" } ],</p>

<p>And to the `require` section</p>

<p>"require": { "az-digital/az_module_name": "dev-main" },</p>

<p><strong>Step six</strong>: delete the composer.lock file and add and commit all changes.<br />
Before committing and after adding you should see this in&nbsp;git status</p>

<p>Changes to be committed: (use "git restore --staged &lt;file&gt;..." to unstage) new file: auth.json modified: composer.json deleted: composer.lock</p>

<p><strong>Step seven</strong>: push to dev and check pantheon dashboard for any errors, or run composer install.</p>

<p><br />
Congratulations, you can now use github to manage, track, and review your custom modules.</p>

<p><br />
<strong>Security notes</strong>: It is important that you do not store secrets in your private github repository because, anyone with access to your pantheon codebase will have the same access to github that your machine user does.&nbsp; It would be prudent to test your github machine user's access levels to ensure that it can not write to your private repo or do anything else that you don't explicitly specify.</p>
