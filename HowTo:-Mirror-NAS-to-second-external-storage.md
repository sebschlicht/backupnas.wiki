Once your NAS becomes the central location for backups in your home network you might want to protect yourself against data loss.
You should store your data redundantly to avoid losing data in your backup system in case of a single disk failure.
For example, you could mirror the data to an external storage such as an external hard drive.

This particularly useful if your NAS stores all its data on an external hard drive anyway because it's more likely to fail.
If your NAS is based on a single-board computer this will be most likely the case, due to insufficient internal storage.
A bonus feature is the ability to take away the second external storage, leaving your NAS and all its services intact.

Let's say you have an external storage mounted to `/mnt/nas/primary` where your NAS data resides in.

Now plug in another external storage and mount it to `/mnt/nas/secondary`, for example.
You could now use `rsync` to mirror the first external storage (or any of its directories) to the second one.

For convenience, open *root*'s crontab

    sudo crontab -e

and create a cronjob to mirror the data at 4 a.m. of each 1st of a month:

    # Mirror NAS - Sync primary to secondary external storage.
    0 4 1 * * rsync -ast --delete /mnt/nas/primary/ /mnt/nas/secondary

Mind the trailing slash of the first argument.