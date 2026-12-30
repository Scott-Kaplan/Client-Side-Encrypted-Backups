# Client Side Encrypted Backups
Easy to use, with safeguards against incomplete backups.
## Overview
Each backup packages changed files into a timestamp-named tar archive, encrypts it, and then uploads it. The program advances its change-tracking timestamp only after the transfer completes, so files from an interrupted transfer remain eligible for the next backup. By default, the first backup is full and later backups are only incremental.

## Backup Workflow
```mermaid
flowchart TD
	A[Start backup] --> B[Find new or changed files from configured paths]
	B --> C[Exclude paths matching config files 5-7]
	C --> D{Files remain?}
	D -- No --> E[Nothing to back up]
	D -- Yes --> F[Review file list and approve]
	F --> G[Create tar archive]
	G --> H[Encrypt locally with ccrypt]
	H --> I[Upload encrypted archive over SFTP]
	I --> J{Transfer completed?}
	J -- Yes --> K[Advance change-tracking timestamp and log backup]
	J -- No --> L[Leave timestamp unchanged; files remain eligible next time]
```
![Static version of the backup workflow](docs/backup-workflow.svg)

## Requirements
* A computer running Linux
* Access to a SFTP server (in the cloud, at your office, at your place, anywhere).  This is where your backups will be stored.

## To Backup
```console
user:~$ backup no-label|label-name
```
**Examples**
```console
user:~$ backup no-label
user:~$ backup secrets-of-the-world
```
**Examples of what the backup will be named on the server**
```bash
hp-desktop**2026-12-08__04:13pm
hp-desktop**secrets-of-the-world**2026-12-08__04:13pm
```
## To Restore
```console
user:~$ restore name-of-backup
```
**Examples**
```console
user:~$ restore hp-desktop**2026-12-08__04:13pm
user:~$ restore hp-desktop**secrets-of-the-world**2026-12-08__04:13pm
```
## Installation
1.  Clone the repo
	* 	**git clone https://github.com/Scott-Kaplan/Client-Side-Encrypted-Backups.git**
2.  **cd Client-Side-Encrypted-Backups**
3.  **sudo ./install.sh** (Note: 'sudo' is required because all built binaries are copied to /usr/local/bin)

## Setup Instructions

The numbered configuration files are in `$HOME/.cloudbuddy/input`:

| File | Purpose |
| --- | --- |
| `[1] search_this_list_for_changes` | Paths to scan for new or changed files. |
| `[2] username_and_domain` | SFTP account in `user@server` form. |
| `[3] landing_directory` | Directory on the SFTP server where backups are uploaded. |
| `[4] computer_name` | Name included in the backup filename. |
| `[5] don't_backup_files_that_start_with_this` | Excludes paths that start with any listed text. |
| `[6] don't_backup_files_that_end_with_this` | Excludes paths that end with any listed text, such as `.o`. |
| `[7] don't_backup_files_that_contain_this` | Excludes paths containing any listed text. |

Put each entry on its own line. Leave unused exclusion files [5] - [7] blank; blank lines and lines beginning with `#` are ignored. The separate `timeStampMarker` file tracks which changes have already been backed up.

1.  Enter your information in config files [1] - [4], which are located in- $HOME/.cloudbuddy/input<br>
	  **Note: leave config files [5] - [7] blank for this step**
2.  Do a backup (see the **To Backup** section above for usage).  It will ask you if you approve of the files that will go into the backup.  If you see a file that you don't want to be in the backup, follow these steps:
	- 	select: `Do not continue with the backup`
	-   add it to one of these config files: [5], [6] or [7]
	-   run again

## Notes
* If you don't want to be prompted for your SFTP password every time that you do a backup (or a restore),
	then you can setup SSH public-key authentication.
* A log containing all files that you have backed up is located here: $HOME/.cloudbuddy/log/completed_backups
* By default, the first backup is a full backup and every future one thereafter is incremental.
* [ccrypt](http://ccrypt.sourceforge.net/) provides the encryption for Client-Side-Encrypted-Backups.
* (Ignore this section unless you want to alter the default behavior of Client-Side-Encrypted-Backups for some specific reason).  Files that are created or modified after the timestamp on the timeStampMarker file will go into your backup as per your config file 1 minus config files 5-7 settings.  Some examples below change the timestamp on the timeStampMarker file.
```bash
	# If you'd like a file to be in your next backup that hasn't changed since the previous backup
	# you can include it by refreshing it's timestamp
	touch path/file-name
	
	# set the timestamp of the timeStampMarker file to Epoch ()
	touch --date=@0 $HOME/.cloudbuddy/input/timeStampMarker

	# set the timestamp of the timeStampMarker file to 10pm on 1/1/2000
	touch -d "01 Jan 2000 20:00:00" $HOME/.cloudbuddy/input/timeStampMarker

	# set the timestamp of the timeStampMarker file to 4:13pm on 12/8/2026
	touch -d "8 Dec 2026 16:13:00" $HOME/.cloudbuddy/input/timeStampMarker
```
