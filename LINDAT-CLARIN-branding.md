#LINDAT/CLARIN branding

The instruction helps to configure KonText with LINDAT/CLARIN branding:

1. Clone “releases” branch at  https://github.com/ufal/lindat-common/tree/releases.
   
   The repo should be cloned to /your_path_to_kontext/kontext/public/files/themes/. 

   This allows users to update Lindat-themes with git pull command.

2. Turn on the lindat_appbar plug-in by changing the following elements in config.xml
   ```html
  <application_bar>
    <module>lindat_appbar</module>
    <js_module>lindatAppBar</js_module>
    <template_cs extension-by="lindat">/your_path_to_kontext/kontext/public/files/themes/lindat-common/cz/header.htm</template_cs>
    <template_en extension-by="lindat">/your_path_to_kontext/kontext/public/files/themes/lindat-common/en/header.htm</template_en>
    <css_url extension-by="lindat">https://lindat.mff.cuni.cz/services/kontext/files/themes/lindat/public/css/lindat.css</css_url>
</application_bar>
```

3. Turn on the lindat_footer_bar plug-in by changing the following elements in config.xml
   ```html
  <footer_bar>
    <module>lindat_footer_bar</module>
    <js_module>lindatFooterBar</js_module>
    <template_cs extension-by="lindat">/your_path_to_kontext/kontext/public/files/themes/lindat-common/cz/footer.htm</template_cs>
    <template_en extension-by="lindat">/your_path_to_kontext/kontext/public/files/themes/lindat-common/en/footer.htm</template_en>
    </footer_bar>
```