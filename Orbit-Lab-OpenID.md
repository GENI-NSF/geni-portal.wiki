The [ORBIT Lab](http://orbit-lab.org) uses [mod_auth_openid](https://github.com/bmuller/mod_auth_openid) for its relying party implementation. There appears to be [a bug in mod_auth_openid](https://github.com/bmuller/mod_auth_openid/issues/4) that causes it to get out of sync with the portal's OpenID server when the portal is restarted. This has to do with cached encryption nonces.

The workaround is for an ORBIT administrator to manually delete mod_auth_openid's cached nonces:

```
rm /tmp/mod_auth_openid.db
```

This causes mod_auth_openid to fetch the current nonces from the portal server.
