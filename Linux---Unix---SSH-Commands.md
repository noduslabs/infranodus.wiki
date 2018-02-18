Edit cronjobs:

`crontab -e`

List cronjobs:

`crontab -i`

Setup cron jobs

Every 5 mins:
`*/5 * * * * ~/executable/script`

Every day at 14.10:
`10 14 * * * ~/executable/script`

VIM editor commands:
A to append to the end of the line
Esc to quick insert mode
:wq - write and quit
:q - quit without writing
[more here](http://www.radford.edu/~mhtay/CPSC120/VIM_Editor_Commands.htm)

Create file:
`touch filename`

Good editor:
`nano filname`

Remove directory and all its contents:
`rm -r /folder`

Copy directory and all its contents (inc hidden files) to a folder that has a date, time, hour in its name:
`cp -r ~/from/folder/. ~/to/folder-$( date +%Y%m%d )`

To make that command executable, add to the beginning
`#!/bin/sh`

To make a file executable:
`chmod -x file_name`

Directory size:
`du -hs ~/folder-name`

Copy a file from the server to the local machine:
`scp -r your_username@remotehost.edu:backups/ /some/local/directory`

See paths:
`$PATH`

See symlink 
`whereis java`


