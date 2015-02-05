```bash
git clone https://github.com/mozilla/gecko-dev.git gecko-dev-universalchardet
cd gecko-dev-universalchardet
git filter-branch --subdirectory-filter extensions/universalchardet HEAD
```

or 

```bash
git clone https://github.com/mozilla/gecko-dev.git
cp -r gecko-dev gecko-dev-universalchardet 
cd gecko-dev-universalchardet 
git filter-branch --subdirectory-filter extensions/universalchardet HEAD
```

and

```bash
cd gecko-dev-universalchardet 
git remote add pyyoshi git@github.com:PyYoshi/gecko-dev-universalchardet.git
git push -f pyyoshi master
```