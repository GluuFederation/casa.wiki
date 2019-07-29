## Show intro messages
It is up to you showing users some intro text

## Download files
Download the casa 4.0 installer to a temp location (eg. /tmp) inside chroot and extract it (eg. /tmp/casa). 

Currently we have beta links only, eg. `https://repo.gluu.org/debian/pool/main/stretch-testing/gluu-server-4.0_55-beta1~Db9stretch_amd64.deb`.

## stop casa service

## oxd

Casa 4.0 requires oxd 4.0 while Casa 3.1.6 used oxd 3.1.4 (socket only or socket + https flavor), thus we should automate the oxd upgrade the following way:

- If oxd 3.1.4 is installed in chroot, warn the user (show yes/no prompt) that it will be removed and replaced by oxd 4.0
   - If user hits 'no', show `An oxd 4.0 instance is required for this product to run.` and exit the upgrade tool.
   - Otherwise, uninstall oxd 3.1.4 and install oxd 4.0 (package found at /tmp/casa/opt/gluu-server/opt/dist/oxd)

- If no oxd installation was detected, show the following message:

   ```
   Your current casa installation points to an oxd 3.1.4 server located at {host}:{port}. 
   Casa 4.0 now depends on oxd 4.0, do you have an oxd 4.0 installation available? [y|N]
   ```
   where `host` and `port` values can be found in `oxd_config` section of file `/etc/gluu/conf/casa.json`

   - If user hits 'no', show prompt `Install oxd-server on this host now? [y|N]`
      - If user hits 'no', show `An oxd 4.0 instance is required for this product to run.` and exit the upgrade tool.
      - Otherwise install oxd 4.0 (package found at /tmp/casa/opt/gluu-server/opt/dist/oxd)

   - Otherwise, show prompt `Enter the URL + port of your oxd-server` and parse the URL (as a guide use [this](https://github.com/GluuFederation/casa/blob/version_3.1.6/installer/setup_casa.py#L208-L220)

The intent of this section is grabbing host and port of oxd 4.0 (it will be `localhost` and `8443` if oxd was installed locally by the upgrade process), or whatever the user entered when prompted `Enter the URL + port of your oxd-server`.

## External Config files updates

Update Apache .conf file changing casa port 8091 -> 8099

Update port in the equivalent file for this: https://github.com/GluuFederation/community-edition-setup/blob/version_3.1.6/templates/jetty/casa

And any other places you consider so the casa service starts and stops appropriately

## Update casa war file

Move file /tmp/casa/opt/gluu-server/opt/dist/gluu/casa.war to /opt/gluu/jetty/casa/webapps

## Update installer files

Move files in /tmp/casa/opt/gluu-server/install/community-edition-setup to /install/community-edition-setup

## Update configuration file


"authorized-clients"
"custom-branding"
"strong-authn-settings"
"account-linking"
"inwebo-plugin"