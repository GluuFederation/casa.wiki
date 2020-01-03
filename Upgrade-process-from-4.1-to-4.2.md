- Move /etc/gluu/conf/casa.json contents to database (as in https://github.com/GluuFederation/casa/issues/96)

- If /opt/gluu/jetty/casa/casa-cors-domains exists, create a new key in the json configuration whose value is an array of strings. Every element of the array must contain every line found in the file

Example:

If `casa-cors-domains` contains

```
http://acme.com
https://some.gluu.foo
```

we should add to `oxConfApplication` the following:

```
allowed_cors_domains: ["http://acme.com", "https://some.gluu.foo"]
```

Update acct linking plugin

Since the app is open sourced, `/opt/dist/gluu/casa-al` does not exist anymore. The 2 files (xhtml + scripts) can be grabbed directly from github: https://github.com/GluuFederation/casa/tree/master/plugins/account-linking/extras

The jar file is here