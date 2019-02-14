To further protect your data against loss, you may want to mirror the data stored inside your NAS to a (second) external storage.

Let's say you have an external storage mounted to `/mnt/nas/primary` where your NAS data resides in.

Now plug in another external storage and mount it to `/mnt/nas/secondary`, for example.
You could now use `rsync` to mirror the first external storage (or any of its directories) to the second one.

For convenience, open *root*'s crontab

    sudo crontab -e

and create a cronjob to mirror the data at 4 a.m. of each 1st of a month:

    # Mirror NAS - Sync primary to secondary external storage.
    0 4 1 * * rsync -ast --delete /mnt/nas/primary/ /mnt/nas/secondary

Mind the trailing slash of the first argument.