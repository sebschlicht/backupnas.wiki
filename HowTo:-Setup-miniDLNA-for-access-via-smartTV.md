Once you have your NAS up and running, you may wish to maximize the use of your data on disk.
For example, you may want to make (certain) videos, images and music files on your NAS accessible for devices such as smartTVs.
One approach would be to use [DLNA](https://en.wikipedia.org/wiki/Digital_Living_Network_Alliance).

## Install Requirements

A commonly used DLNA implementation for Unix is [`miniDLNA`](https://wiki.ubuntuusers.de/ReadyMedia/).
You can install it via

    sudo apt-get install minidlna

and add its user to the NAS user's group

    sudo adduser minidlna www-data

## Configuration

Open the configuration file (`/etc/minidlna.conf`)

    sudo nano /etc/minidlna.conf

and apply new values to the following fields.

Field | Value | Description
----- | ----- | -----------
media_dir | V,/mnt/nas/primary/videos | Media type and path
root_container | B | Default view type, here *Browse*
friendly_name | NAS | Name as displayed on devices

### Automatic File Scan

miniDLNA constructs and uses an index over your files which has to be updated when files change.
You may want to manually update the index via

    sudo service minidlna force-reload

However, you may wish to have the index reconstructed from time to time.
To get this behavior, simply open the crontab for the miniDLNA user

    sudo crontab -u minidlna -e

and add a proper cronjob, e.g. to update the index daily at 6 a.m.:

    0 6 * * * /usr/sbin/minidlnad -R
