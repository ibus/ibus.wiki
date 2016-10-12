Install IBus on Debian

Phase-Deploy

To install iBus, use the following command.
```
sudo apt-get install ibus-libpinyin # or other engine(s) you want
im-switch -s ibus
# logout and re-login
ibus-setup # add input methods you want
or add input source in settings -> Region & language in GNOME desktop. 
```

## Note: ##

1. The iBus version is 1.5.9 in the stable distribution("Jessie"), and later in both testing and sid.