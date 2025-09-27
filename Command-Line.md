The tablo_fetch command line tool is a bash script for UNIX and UNIX like systems to provide basic interaction from the command line for listing and extracting videos from the tablo network attached PVR. It is NOT a CGI script.

# Usage: 

`tablo [list | get {rec_id} {title} | details {rec_id} | address | help]`

>         list       summarizes the manually schedule recordings in the local database.
>         get        fetches the item from the tablo and saves it as a .mp4 file
>                    the rec_id and title must be specified
>         details    provide more details about a recording
>         address    attempt to find tablo attached to local network
>         help       show this message

# Requirements

* bash - https://www.gnu.org/software/bash/
* wget - https://www.gnu.org/software/wget/
* ffmpeg - https://ffmpeg.org/