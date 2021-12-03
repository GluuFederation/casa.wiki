**Notes**: 
- Instructions here apply in an LDAP-based setup
- Hostname used was `jans.kt.co`

# Client

Register an OIDC client with the following (change hostname accordingly):

- Redirect URI: `https://jans.kt.co/casa`
- Redirect logout URI: `https://jans.kt.co/casa/bye.zul`
- Front channel logout URI: `https://jans.kt.co/casa/autologout`
- Scopes: openid, profile, user_name, clientinfo
- Response type: code
- Grant types: refresh_token, client_credentials, authorization_code

# Database

Import the following taking into account the client registration details:

```
dn: ou=casa,ou=configuration,o=jans
objectClass: jansAppConf
objectClass: top
ou: casa
jansConfApp: {
    "enable_pass_reset": true,
    "oidc_config": {
        "authz_redirect_uri": "...",
        "post_logout_uri": "...",
        "frontchannel_logout_uri": "...",
        "scopes": ["openid", ... etc ],
        "op_host": "jans.kt.co",
        
        "client": {
            "clientId": "...",
            "clientSecret": "...",
            "clientName": "..."
        }
    } 
}
```

