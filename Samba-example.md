**Preliminary**
>If you want to dig into this example and haven't read the [examples overview](examples) yet, you may want to read it first. It describes the overall setting including what we want to achieve.
>
>In order to mount the Samba share to your local machine, make sure to have [*cifs*](https://wiki.ubuntuusers.de/Samba_Client_cifs/) available (`sudo apt-get install cifs-utils`).

# Samba setup

To push the listed directories to a Samba server's (*pi*) share (*sebschlicht*), we first have to mount the share, e.g. to `/mnt/nas.pi`.
To do so, we add a entry to *fstab* using [*cifs*](https://wiki.ubuntuusers.de/Samba_Client_cifs/)

**/etc/fstab**:

    ...
    # mount Samba share sebschlicht for backups
    //pi/sebschlicht  /mnt/nas.pi  cifs  user,noauto  0  0

and create the mount point for the user.
You could (or rather should) use a location that the user has access to anyway.

    sudo mkdir -p /mnt/nas.pi
    sudo chown sebschlicht:sebschlicht /mnt/nas.pi

Now we need to specify the mountpoint in the *NB* configuration, so that *NB* mounts it prior to pushing the files.

**~/.nb/samba.config**:

    NB_MOUNTPOINT=/mnt/nas.pi

For now, *NB* doesn't have any credentials to mount the Samba share.
The most secure way is to specify the username in the *NB* configuration and let *NB* prompt the user for his Samba user password.

**~/.nb/samba.config**:

    NB_MOUNTPOINT=/mnt/nas.pi
    NB_SAMBA_USER=sebastian

Then we have to create a mapping file that maps all the local user directories to paths within the *mounted* Samba share. 

**~/.nb/samba.map**:

    /data/sebschlicht/documents/ /mnt/nas.pi/userdata/sebastian/documents
    /data/sebschlicht/music/ /mnt/nas.pi/userdata/sebastian/music
    /data/sebschlicht/pictures/ /mnt/nas.pi/userdata/sebastian/pictures
    /data/sebschlicht/scripts/ /mnt/nas.pi/userdata/sebastian/scripts
    /data/sebschlicht/videos/ /mnt/nas.pi/userdata/sebastian/videos

Using this mapping file, *NB* will push the content of `/data/sebschlicht/documents` to `/mnt/nas.pi/userdata/sebastian/documents` and thus to the mounted Samba share.
And so on.

Now we have to add our mapping file to the *NB* configuration:

**~/.nb/samba.config**:

    NB_MAPPING_FILE=~/.nb/samba.map
    NB_MOUNTPOINT=/mnt/nas.pi
    NB_SAMBA_USER=sebastian

Finally activate the config.

    ln -s ~/.nb/samba.config ~/.nb/backup.config

That's it.
The next time the user logs into his account and backups haven't been made for a day, *NB* will push our directories to their respective location on the mounted Samba share.

## Related

* [HowTo: Setup a Samba server](../HowTo\:-Setup-a-NAS-using-Samba): See how to setup a NAS based on a Samba server that allows user-private and public shares.