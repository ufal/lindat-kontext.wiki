## Extensions to upstream
* global section
  * `<http_host>` - in complicated proxy setups use to define the host part of root url [#128](https://github.com/ufal/lindat-kontext/pull/128)
  * `<default_shuffle>` - 0/1 to turn the shuffle on/off
* plugins/db
  * shards - ??
* plugins/auth
  * discojuice config
```
<metadataFeed extension-by="lindat">https://lindat.mff.cuni.cz/repository/xmlui/discojuice/feeds</metadataFeed>
<service_name extension-by="lindat">LINDAT-KONTEXT Login</service_name>
<response_url extension-by="lindat"></response_url>
<local_action extension-by="lindat">/services/kontext-staging/staging/user/loginx</local_action>
<external_deps extension-by="lindat">
  <lib name="discojuice" shim="jquery">//lindat.mff.cuni.cz/aai/discojuice/discojuice-2.1.en.min</lib>
  <lib name="aai" shim="jquery, discojuice">//lindat.mff.cuni.cz/aai/aai</lib>
</external_deps>
```
*
  * `<entitlements_to_groups>` - [[Corpora authentication]]