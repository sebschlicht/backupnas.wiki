Once you configure backups to a remote machine on multiple devices, this machine becomes the central backup location.
You might want to protected yourself from data loss on this machine, e.g. by mirroring the data to an external storage.
This is particularly true, if your backup machine is a single-board computer that stores the backup on an external USB drive already.

Assume you have an external storage mounted to `/mnt/nas/primary` where your NAS data resides in.
We could plug in another external storage, mount it to `/mnt/nas/secondary` and configure a crobjob to synchronize the drives on a regular basis.

For convenience, open *root*'s crontab

    sudo crontab -e

and create a cronjob to mirror the data at 4 a.m. of each 1st of a month:

    # Mirror NAS - Sync primary to secondary external storage.
    0 4 1 * * rsync -ast --delete /mnt/nas/primary/ /mnt/nas/secondary

Mind the trailing slash of the first argument.
