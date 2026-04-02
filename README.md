Example configuration of autofs for use with Samba
==

Put these files into `/etc/auto.master.d`, set owner to `root`, change permissions to 600.

In *samba.autofs* edit the base path for Samba shares (/home/user/Samba). I highly recommend using a subdir in your user home directory like in the example and not something like `/var/Samba`: in the latter case I had weird problems in GNOME such as PC going to suspend only after a minute-long timeout.

In *samba.shares* edit the name of a share subdir (COMPUTER-shared), remote IP and share name (://192.168.0.100/shared). Create as many similar lines as needed for your shares.

In *user.credentials* edit username and password. Note that these should be the remote Samba username and password set with `smbpasswd`, not your system credentials. You can create more than one credentials file if needed, just set the path accordingly in *samba.shares*.

