### Deluge

If you are using Deluge, perform the following steps to configure postprocessing for "TorrentToMedia":

1. Rename the autoProcessMedia.cfg.sample to autoProcessMedia.cfg and edit the parameters:
  - [Torrent] uselink = 
    - `hard` to allow hard-linking of files (quicker and less harddisk used, if download and final location are on the same hard-disk)
    - `sym` to create a sym-link of files
    - `move` to move files
    - `no` to just create a copy.
		**Any movement across hard disks / network MUST use `no`**		
  - [Torrent] categories: all categories/labels/sub-directories used by your downloader.
    `music,music_videos,pictures,software`
  - [Torrent] compressedExtentions: all extensions you want to be identified and extracted
    `.zip,.rar,.7z,.gz,.bz,.tar,.arj`
  - [Torrent] mediaExtentions: all extensions you want to be identified as videos and processed.
    `.mkv,.avi,.divx,.xvid,.mov,.wmv,.mp4,.mpg,.mpeg,.vob,.iso`
  - [Torrent] metaExtentions: all other extensions you want to be processed. other extensions will be ignored.
    `.nfo,.sub,.srt,.jpg,.gif`
  - [Torrent] outputDirectory: you must set the absolute path to extract videos to. This destination should be different to your download complete folder. It is a temporary location for the copied/linked files. If files are downloaded to /media/download/complete/ Then set the outputDirectory to `/media/download/process/` or something similar.
  - [CouchPotato] | [SickBeard] | [NzdDrone] | [HeadPhones] | [Gamez] | [Mylar]: 
		Configure the remaining settings as describes in the wiki pages for each media tool.

2. In Deluge, enable the plugin in the Plugins menu in Preferences.
  - For the webUI; reopen the Preferences menu for the Execute plugin to be available.
	Note: After enabling this plugin Deluge may require restarted for it to work properly.
  - The events Torrent Complete should be selected and the full path to the script entered.
		`/usr/local/deluge/nzbToMedia/TorrentToMedia.py`	

3. Output from TorrentToMedia will be logged the scripts reside, in a file called `logs/nzbToMedia.log`