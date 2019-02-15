>This document contains initial thoughts that were considered when the idea of *NB* and the backup concept it's part of came up.
>Hence it's **not intended for users** but a documentation document of the *NB* development.

This document researches and describes the requirements for a home NAS to backup files.
This includes methods to communicate with the NAS, permissions and folder structures on file level and security concerns.
Thus not only the NAS with its components but also related devices, the OS and configurations are of concern.

## Requirements

Requirements are split up into three groups:
1. Compatibility (with clients including administrators) 
1. Availability (of the system and the data it's storing)
1. Security (of the system and the data it's storing)

### Compatibility

* All systems SHOULD be able to read from the NAS.
* Windows and Linux systems MUST be able to read from the NAS.
* The NAS SHOULD be mountable from Linux systems.
* The NAS system SHOULD be accessible via SSH.
* The NAS SHOULD be readable/writable via SSH.

### Availability

* The NAS SHOULD be available at any time.
* It COULD be available from any location in this world.
* If the NAS goes down, there MUST be a backup system available, with data that SHOULD not be older than 2 days.
* There SHOULD be a way to undo changes and revert files to their status of at least 2 weeks before.

### Security

* The NAS MUST authenticate users to ensure they're allowed to access the NAS.
* It MUST be able to limit write and SHOULD be able to limit read access of certain directories to certain users.
* It SHOULD encrypt incoming and outgoing traffic.
* It COULD be able to match Linux users on the filesystem to Windows users accessing the NAS and vice versa.

## Setup: Samba@RaspberryPi

Requirements Group | Requirement | Priority | Status | Solution
------------------ | ----------- | -------- | ------ | --------
Compatibility      | universal   | SHOULD   | Ok     | SMB protocol
Compatibility      | used-os     | MUST     | Ok     | SMB protocol
Compatibility      | linux-mount | SHOULD   | Ok     | `cifs-utils`
Compatibility      | ssh-admin   | SHOULD   | Ok     | Raspbian on Pi, using SSH keys
Compatibility      | ssh-rw      | SHOULD   | Ok     | proper file permissions
Availability       | available   | SHOULD   | Ok     | Pi (low power consumption) and hard drive with sleep mode
Availability       | remote      | COULD    | Ok     | VPN
Availability       | backup      | MUST     | Ok     | "RAID-1" (mirroring) on second NAS / hard drive
Availability       | backup-new  | SHOULD   | Ok     | cronjob to sync data root folders
Availability       | undo        | SHOULD   | Failed | propose: weekly backup rotation, keep up to 4 versions
Security           | auth        | MUST     | Ok     | Samba config (`guest ok`), SSH
Security           | rights-w    | SHOULD   | Ok     | Samba config (`write list`)
Security           | rights-r    | COULD    | Ok     | Samba config (`valid users`)
Security           | encryption  | SHOULD   | Failed | propose: Samba config (`encryption`)
Security           | rights-linux | COULD   | Ok     | Samba (maps Samba users to system users)
