**Notes**: 
- Instructions here apply in an LDAP-based setup with Jetty 9
- Hostname used was `jans.kt.co`

## Client

Register an OIDC client with the following (change hostname accordingly):

- Redirect URI: `https://jans.kt.co/casa`
- Redirect logout URI: `https://jans.kt.co/casa/bye.zul`
- Front channel logout URI: `https://jans.kt.co/casa/autologout`
- Scopes: openid, profile, user_name, clientinfo
- Response type: code
- Grant types: refresh_token, client_credentials, authorization_code

## Database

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

## Jetty base

Adjust to suit your needs:

```
export JETTY_HOME=/opt/jetty
cd /opt/jans/jetty
mkdir casa && cd casa
mkdir plugins

java -jar $JETTY_HOME/start.jar --create-startd
java -jar $JETTY_HOME/start.jar --add-to-start=jsp,servlet,http,deploy,console-capture,cdi-decorate
cd webapps/
wget https://maven.gluu.org/maven/org/gluu/casa/5.0.0-SNAPSHOT/casa-5.0.0-SNAPSHOT.war
mv casa-5.0.0-SNAPSHOT.war casa.war
```

Startup test:
```
java -jar -Dserver.base=/opt/jans/jetty/casa -Djans.base=/etc/jans -Dlog.base=/opt/jans/jetty/casa $JETTY_HOME/start.jar
curl -k -i https://jans.kt.co/casa/health-check
```
