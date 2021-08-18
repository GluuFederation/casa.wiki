## oxd configuration change

In casa configuration (attribute `oxConfApplication`) add the following to section `oxd_config`: `protocol: "https"`

In other words:

```
{
...
   "oxd_config" {
   ...
      , "protocol": "https"
   }
}
```

ref issue: https://github.com/GluuFederation/casa/issues/139

## 2fa plugins settings change

If the following path exists in casa configuration `plugins_settings` > `strong-authn-settings` > `basic_2fa_settings`, add the following: `"allowSelectPreferred":false`

i.e:

```
{
...
   "plugins_settings" {
   ...
      "strong-authn-settings" {
      ...
         "basic_2fa_settings": {
            , "allowSelectPreferred" : false
         }
      }
   }
}
```