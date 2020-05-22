Nearly all UNIX-based systems ship with a folder structure that stores all user data in dedicated folders inside the home directory.
It roughly looks like this:

    ~/
    --Documents/
    --Downloads/
    --Dropbox/
    --Music/
    --Pictures/
    --Videos/

    TODO: WIP, does not reflect the current implementation

This is a great starting point, for it should contain all your personal data.
That's why the default configuration will backup your entire home directory.

However, there are some folders that are stored in the cloud already and probably do not need to be backed up.
For this reason, home directory subfolders such as `Dropbox` or `Google Drive` will be excluded from the backup.

If you're using `git` for some of your projects, these will be stored remotely but it's unclear if this is the most recent version.
You may want to exclude these projects and manually ensure that you've pushed the most recent version.
Alternatively, you may want to exclude `.git` index folders for comparing huge amounts of small files with a remote backup location one-by-one is highly inefficient.

TODO: can we speed this up by bulking particular folders?
