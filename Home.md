# Home

Fork of https://git.sr.ht/~zondo/ifm

## HACKING

### git setup
```
git remote add zondo https://git.sr.ht/~zondo/ifm
git config --local user.name USERNAME
git config --local user.email EMAIL@ADDRESS
```

### build
```
autoreconf -iv
# ifm-5.4
./configure CFLAGS='-fcommon'
# ifm-5.5
./configure
make
make install
```

## USER DOCUMENTATION
http://ifm.readthedocs.org/
