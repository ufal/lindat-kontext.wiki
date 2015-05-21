#LINDAT KonText development

## Vagrant

See https://github.com/ufal/lindat-kontext-vagrant.


## Compile resources


```
./node_modules/.bin/grunt
```

## Generate locale po

```
find -name *.py | xargs xgettext -L python --from-code=UTF-8
```
(for manual merging only)

## Compile localisation

```
msgfmt locale/cs_CZ/LC_MESSAGES/ske.po  --output-file locale/cs_CZ/LC_MESSAGES/ske.mo
```

