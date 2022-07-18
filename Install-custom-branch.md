In the case you want to install a custom branch for this fork of [homebridge-eufy-client](https://github.com/homebridge-eufy-security/plugin) or any other plugin for that matter you can follow this guide.
Most likely you were asked for this due to debugging issues, that may have come up.

## General Information

This plugin utilises another repo/library ([eufy-security-client](https://github.com/bropat/eufy-security-client)) to connect to the eufy cloud and therefore to your eufy devices. In some cases an issue you might face is caused by the underlying library and cannot be fixed easily in the plugin itself.

To debug such issues it might be needed that a forked library is used. That's what is explained on this page.

Under normal circumstances this process should not interfere with your HomeKit setup. You'll just uninstall your current plugin version and install the custom one. Homebridge itself doesn't see a great difference. But of course there's never a guarantee - so I'd advise you to backup your configuration beforehand. This way you can always rewind to a working state.

## Requirements

* You need terminal (ssh) access to the machine that's running homebridge.
* You should have ´git´ installed, since it makes the process much easier.
* `npm` and `node` have to be installed (which is most likely the case, since you're running homebridge)
* hombridge itself has to be installed via `npm` (e.g. `sudo npm install -g --unsafe-perm homebridge homebridge-config-ui-x`) the method via `apt` seems to not work at the moment

## Install custom version

1. Uninstall the already installed plugin version: `sudo npm uninstall -g homebridge-eufy-security` (You need root permissions for this)
2. Somewhere (most likely the home-dir) on the system create a new folder `homebridge-eufy-security` and change into this new directory. The naming is important so please stick with it.
3. git clone the custom branch (most likely you got a branch name from me) with

   `git clone --recursive --branch *input_the_branch_name_here* https://github.com/thieren/Homebridge-eufy-plugin.git .`

   (the `.` at the end is important)
   This fetches all the plugin source code as well as the source for the custom library into the folder
4. change into the library folder: `cd eufy-security-client`
5. run `npm install && npm run build`
6. change back `cd ..`
7. again run `npm install && npm run build`
8. Lastly to install this to homebridge you'll have to run `sudo npm install -g .` (again mind the `.`)

Now when you get back to the Homebridge UI and go to `Plugins` you should see the 'new' custom eufy plugin. Since you likely had already set up some config, it should work out of the box. Just restart the homebridge service once and we can get to debug your issue.

## Update custom branch

If I updated the branch you can add the changes by going into the directory of the custom branch and run:

`git pull && git submodule update`

After this you will have to rebuild the plugin and library. So please repeat steps 4. - 7. from the installation section.

## Get back to normal version

Rewind to the normal version is just as easy:

1. First uninstall the plugin like before: `sudo npm uninstall -g homebridge-eufy-security`
2. Now you can install the official plugin again via the Homebridge UI or on the terminal: `sudo npm install -g homebridge-eufy-security@latest`


