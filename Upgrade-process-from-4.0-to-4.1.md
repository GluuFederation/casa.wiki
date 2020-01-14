Stop casa

Replace casa war: https://ox.gluu.org/maven/org/gluu/casa/4.1.0.Final/

Copy (overwriting if needed) [these files](https://github.com/GluuFederation/casa/tree/version_4.1.0/extras/scripts) to `/opt/gluu/python/libs`

Update Casa scripts (https://github.com/GluuFederation/community-edition-setup/blob/version_4.1.0/static/extension/person_authentication/Casa.py and https://github.com/GluuFederation/community-edition-setup/blob/version_4.1.0/static/extension/client_registration/Casa.py)

Update setup_casa.py and casa_cleanup.py scripts

Apply plugin updates (see below)

Start casa

## Plugin updates

For every `.jar` file in `/opt/gluu/jetty/casa/plugins` do:

- Run `jar -xf <jar_file> META-INF/MANIFEST.MF` 

- Open `META-INF/MANIFEST.MF` (it's a properties file) and lookup entry `Plugin-Id`
- If `Plugin-Id` is found in the table above, remove the jar file and download the new plugin file:

|Plugin-Id|Plugin file|
|-|-|
|strong-authn-settings|???|
|account-linking|???|
|authorized-clients|???|
|custom-branding|???|
|inwebo-plugin|???|

- Remove META-INF directory

There are extra instructions for the case of `account-linking`:

- Copy to `/opt/gluu/jetty/oxauth/custom/pages/casa.xhtml` the file found at https://github.com/GluuFederation/casa/raw/version_4.1.0/plugins/account-linking/extras/casa.xhtml

- In the database, update attribute `oxScript` of the custom script with `displayName=casa` with the following contents: 
https://github.com/GluuFederation/casa/raw/version_4.1.0/plugins/account-linking/extras/casa.py. Also increase by one the current value of `oxLevel` in that script.
