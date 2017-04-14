**Preliminary**
>If you want to dig into this example and haven't read the [examples overview](examples) yet, you may want to read it first. It describes the overall setting including what we want to achieve.

# SSH setup

In order to push the listed directories to a remote machine (*pi*) via SSH, we have to specify the remote machine.
We simply set `NB_SSH_REMOTE` in the *NB* configuration file.

**~/.nb/ssh.config**:

    NB_SSH_REMOTE=pi
    
Since we've set a remote, all destination paths are now paths on the remote machine.

>Warning:  
You can't specify SSH credentials at the moment.
Thus SSH will only work using SSH keys.
The user's default SSH key will be used and the user will be prompted to unlock his or her key, if necessary.

Then we have to create a mapping file that maps all the local user directories to paths on *pi*.

**~/.nb/ssh.map**:

    /data/sebschlicht/documents/ /mnt/nas/main/backup/sebastian/documents
    /data/sebschlicht/music/ /mnt/nas/main/backup/sebastian/music
    /data/sebschlicht/pictures/ /mnt/nas/main/backup/sebastian/pictures
    /data/sebschlicht/scripts/ /mnt/nas/main/backup/sebastian/scripts
    /data/sebschlicht/videos/ /mnt/nas/main/backup/sebastian/videos

Using this mapping file, *NB* will push the content of `/data/sebschlicht/documents` to `/mnt/nas/main/backup/sebastian/documents` on the remote machine *pi*.
And so on.

Now we have to add our mapping file to the *NB* configuration:

**~/.nb/ssh.config**:

    NB_MAPPING_FILE=~/.nb/ssh.map
    NB_SSH_REMOTE=pi

Finally activate the config.

    ln -s ~/.nb/ssh.config ~/.nb/backup.config

That's it.
The next time the user logs into his account and backups haven't been made for a day, *NB* will push our directories to their respective remote location on *pi* via SSH using the user's SSH key.