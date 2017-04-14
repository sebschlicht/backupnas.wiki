Here are some configuration examples, namely
1. [SSH example](examples/ssh): backup to a remote machine using SSH access
1. [Samba example](examples/samba): backup to a remote machine that's running a Samba server (e.g. NAS)

In our examples we assume that a user (*sebschlicht*) wants to backup multiple directories containing:
* documents (`/data/sebschlicht/documents`)
* music (`/data/sebschlicht/music`)
* pictures (`/data/sebschlicht/pictures`)
* scripts (`/data/sebschlicht/scripts`)
* videos (`/data/sebschlicht/videos`)

*NB* supports to pass *the* source and *the* destination path as arguments.
However, we have multiple source and destination paths here.
Thus we have to use a [mapping file](configuration#mapping-file).

Due to subtle differences when pushing via SSH and to Samba shares, we need different mapping files in the examples.