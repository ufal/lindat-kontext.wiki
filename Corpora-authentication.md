[PR #120](https://github.com/ufal/lindat-kontext/pull/120) introduces koncept of groups into lindat_auth plugin. These groups come from either entitlement (shibboleth) header or from the redis db.

The value in entitlement header is split on `;` the resulting values are mached against the mapping defined in auth plugins config section:
```
            <entitlements_to_groups extension-by="lindat">
                <entitlement_to_group>urn:cuni:affiliation:staff@org1297.mff.cuni.cz=ufal</entitlement_to_group>
            </entitlements_to_groups>
```
meaning `urn:cuni:affiliation:staff@org1297.mff.cuni.cz` will be mapped to group `ufal`.

The permanent (as opposed to dynamic/shibboleth) groups in database are for now created manually using redis-cli:
```
Hset "12345678@cuni.cz" groups 'group1;group2;group3'
```
Will set the 3 (semicolon separated) groups for user `12345678@cuni.cz`.

There are two implicit groups - `anonymous` and `authenticated`. Every user is in group anonymous and every user that is logged in (id different from anonymous id) is in group authenticated

In the `corplist.xml` you define a new attribute `access` on corpora elements. This is a comma (`,`) separated list of group names whose members have access to the corpus.
If you don't specify the `access` attribute, then the access is set to `anonymous` - accessible by everyone.

Don't put restrictions on your default corpus.

Technically this is achieved by implementing permitted_corpora in auth_plugin and exposing the list in `ajax_get_permitted_corpora` for view.jsx.

The correct function depends on correct setting of **login_url** in auth_plugin config, this should be:
```
<login_url>user/loginx?redirectTo=</login_url>
```
and nothing else. The value is used with get_root_url, so the server name, port and action_path_prefix are correctly prepended. The redirectTo parameter is used for Location after login.

The action_path_prefix including user/loginx requires a valid shibboleth session (webserver/shibboleth config).

The Fallback password auth is still experimental.