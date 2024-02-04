# Welcome to the python-slugify wiki!

### To raise a PR:

1. Clone the repo on your system
```
git clone git@github.com:un33k/python-slugify.git
```

2. Make a branch for your fix or enhancement or new feature
```
git checkout ci; git merge master; git checkout -b feat/<somename>
```

3. Finish your code and test
```
python test
```

4. Verify syntax changes
```
bash format.sh
```

5. Commit your code, and push
```
git add .; git commit -am "reason of commit"; git push
```

6. Go to GitHub and raise a PR against the CI branch of the main repository

# -------------------

### Migrating form `awesome-slugify` 
- Entity decoding is fully disabled only if you specify all three options (entities=False, hexadecimal=False, decimal=False) (https://github.com/un33k/python-slugify/issues/79)

### If you are using IDEs like PyCharm
- In some IDEs (e.g. Pycharm), `from slugify import slugify` might automatically install the missing package for you. In this example, a package called `slugify` will be instead.  To you this package you need to install `python-slugify` yourself. (https://github.com/un33k/python-slugify/issues/81)

### Documentations
- If you want to see a list of options you can pass into `slugify()`, you can refer to the readme file. ([Parameters & Options](https://github.com/un33k/python-slugify#options))

### License
- This package is under the [MIT](https://github.com/un33k/python-slugify/blob/master/LICENSE) license.  This package by default installs `text-unidecode`. But you can instead use `unidecode`.  ([Install Options](https://github.com/un33k/python-slugify#notice))

#### Notes on GPL dependencies
Though the dependencies may be GPL licensed, python-slugify itself is not considered a derivative work and will remain under the MIT license.
If you wish to avoid installation of any GPL-licensed packages, please note that the default dependency text-unidecode explicitly lets you choose to use the [Artistic License](https://opensource.org/license/artistic-perl-1-0-2/) instead. Use without concern.

#### Notes on `Unidecode`
The `unidecode` package is believed to be more advanced than `text-unidecode`, especially regarding some ambiguous charters. 

`Unidecode`:

`𝙎` -> `s`<br/>
`𝘽` -> `b`<br/>
`Input text`: `Drake - WizKid Kyla - One Dance (𝙎𝙇𝙊𝙒𝙀𝘿 + 𝙍𝙀𝙑𝙀𝙍𝘽)`<br/>
`Output slug`: `drake-wizkid-kyla-one-dance-slowed-reverb`

`text-unidecode`:

`𝙎` -> ` `<br/>
`𝘽` -> ` `<br/>
`Input text`: `Drake - WizKid Kyla - One Dance (𝙎𝙇𝙊𝙒𝙀𝘿 + 𝙍𝙀𝙑𝙀𝙍𝘽)`<br/>
`Output slug`: `drake-wizkid-kyla-one-dance`

[more info](https://github.com/un33k/python-slugify/pull/125)

### Versioning 
- This package is called `python-slugify` and keeps its version within the package itself and not in the name. If you see `python-slugify2` or `python-slugify3` etc, they are unauthorized clones.  Please make sure you and your IDE install `python-slugify` in order to get the latest updates. 

### Pretranslation options
- To pre-translate some characters, you can use `replacements` params. (https://github.com/un33k/python-slugify/issues/85)

### Contribution
- Please make sure you raise your PR against the `staging` branch as changelog and versioning must be sorted out prior to merging into master.

### Forking
- python-slugify is the name of this package, it keeps track of versioning internally. Please refrain from forking the package and publishing it to pypi under `python-slugify2` or `python-slugify3`. 
- It will confuse people, it infringes on this package, etc.
- I encourage you to contribute to this package instead to avoid fragmentation 

### Python Support
- We disable test for Python versions that are no longer officially supported, however, the package may still work with those versions. 
- Python 2.7 will lose official support on January 1, 2020, and we will remove it from our tests then. 