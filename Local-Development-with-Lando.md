# Tools required

- VS Code
- Terminal
- GitHub SSH key password (same as netID)

# Setup local dev environment

1. Navigate to local dev folder location
    
    ```
    cd LocalDev/az_quickstart
    ```
    
2. Clone `az_quickstart` main branch into new folder
    
    ```
    git clone https://github.com/az-digital/az_quickstart.git 2132
    ```
    
    *2132 = location of new folder*
    
3. Navigate into new folder
    
    ```
    cd 2132
    ```
    
4. Create new git branch 
    
    ```
    git checkout -b issue/2132
    ```
    
    OR checkout an existing branch
    
    ```
    git checkout issue/2132
    ```
    
5. File > Add folder to workspace
    1. Select folder that was just created in LocalDev > az_quickstart
6. Change .lando.yml file `name:` to something other than az_quickstart
    1. Example: `issue-2132`
    2. Save file
7. Start and install lando
    
    ```
    lando start
    lando install
    ```
    
    1. Rebuild lando if needed
    
    ```jsx
    lando rebuild -y
    ```
    
8. Get URL path of local website
    
    ```
    lando info
    ```
    
9. Log into local website
    1. Navigate to URL from terminal
    2. Navigate to `URL/user`
    3. Login with the following credentials
        1. Username: azadmin 
        2. Password: azadminYYYY
10. Enable demo content
    
    ```
    lando drush en -y az_demo
    ```
    
11. Enable theme debugging (https://github.com/az-digital/az_quickstart/blob/main/CONTRIBUTING.md#theme-debugging)
    1. Clear cache
12. Refresh local website to see newly added demo content
13. Fix code syntax issues
    
    ```
    lando phpcbf
    ```
    
14. Turn on dump array
    1. Add `{{ dump() }}` to the top of any file

## Update Lando

Keep lando up to date with the following command.

```jsx
lando update
```

If running into issue “Lando cannot write to /usr/local/bin!” run the following.

```jsx
composer require drush/drush
```

# Work on issue

1. Make changes on local site with admin UI
2. Export config changes
    1. Export changed config with the following command
        
        ```jsx
        lando drush az-core-distribution-config
        ```
        
    2. OR Copy file contents to export
        1. Files found at this path `/admin/config/development/configuration/single/export`
        2. Delete unnecessary code in exported file
            1. Delete `UUID` line
            2. Delete `_core:` and `default_config_hash:` lines
        3. Paste file contents into code on VS Code
            1. Overwrite contents if file already exists
            2. Create new file if it doesn’t exist already
3. Clear cache
    
    ```
    lando drush cr
    ```
    
4. Save file in VS Code

---

If issues arise, try rebuilding lando install.

```
lando rebuild
lando install
```

Drush command for what you would normally get on the recent log messages page.

```jsx
lando drush watchdog-list
```

# Commit changes locally

1. View status in terminal
    
    ```
    git status
    ```
    
2. Copy path of file that is *not* .lando.yml
    1. Changed or added file
3. View differences in changed file between my branch and main branch
    
    ```
    git diff main <file path>
    j
    q
    exit
    ```
    
    *Use `j` command to expand more lines in file*
    
    *Use `q` command to exit file preview*
    
    *Use `exit` command to exit other previews*
    
4. Add file to branch
    
    ```
    git add modules
    ```
    
5. Track changes that we made
    
    ```
    git status
    ```
    
6. Commit changes to branch
    
    ```
    git commit -m "Changed file for a reason"
    ```
    
7. View changes in this branch
    
    ```
    git status
    git diff main
    j
    q
    ```
    

# Push changes to remote GitHub

1. Push local changes up to GitHub remote
    
    ```
    git push
    ```
    
2. Copy and paste resulting command
    
    ```
    git push --set-upstream origin issue/2132
    ```
    
3. Click on resulting URL to create a new PR
4. Modify PR content
    1. Closes #2132: PR title
    2. Change to draft
    3. Add labels, assign to self, etc.

# Un/reinstall Docker

1. Run the uninstall command
    
    ```jsx
    /Applications/Docker.app/Contents/MacOS/uninstall
    ```
    
2. Move the app icon to the trash
3. Run the other commands below
    
    ```jsx
    rm -rf ~/Library/Group\ Containers/group.com.docker
    rm -rf ~/Library/Containers/com.docker.*
    rm -rf ~/Library/Application\ Support/Docker\ Desktop
    ```
    
4. Reinstall Docker from the website

# Build .js files

1. Run the yarn command
    
    ```jsx
    lando yarn run
    ```
    
2. Select the desired option
    1. `build` builds the .js files at time of command
    2. `watch` builds the .js files as they change
3. Clear cache
    
    ```jsx
    lando drush cr
    ```
    

# Clear Docker memory

Docker accumulates VM disk space over time. It’s important to clear this every so often.

```jsx
docker system prune --volumes
```

View `Containers` , `Images` , and `Volumes` in Docker Desktop to see current disk usage.