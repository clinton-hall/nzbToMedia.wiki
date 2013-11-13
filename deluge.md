### Deluge

If you are using Deluge, perform the following steps to configure postprocessing for "TorrentToMedia":

1. Rename the autoProcessMedia.cfg.sample to autoProcessMedia.cfg and edit the parameters:

	i.   [Torrent} uselink = hard to allow hard-linking of files
		quicker and less harddisk used, if download and final location are on the same hard-disk
		set uselink = none to use normal copy options. 
		Any movement across hard disks / network MUST use "none"
		
	ii.  [Torrent] categories: all categories/labels/sub-directories used by your downloader.
		
		music,music_videos,pictures,software
	
	iii. [Torrent] compressedExtentions: all extensions you want to be identified and extracted
		
		.zip,.rar,.7z,.gz,.bz,.tar,.arj
 	
	iv.  [Torrent] mediaExtentions: all extensions you want to be identified as videos and processed.
		
		.mkv,.avi,.divx,.xvid,.mov,.wmv,.mp4,.mpg,.mpeg,.vob,.iso
	
	v.   [Torrent] metaExtentions: all other extensions you want to be processed. other extensions will be ignored.
		
		.nfo,.sub,.srt,.jpg,.gif

	vi.  [CouchPotato] & [SickBeard] category: you must set the category that is passed from these applications
		If using "blackhole-subdirectory", this is the last folder name used in the blackhole.
		
		e.g. tv or movies
		
	vii. [CouchPotato] & [SickBeard] outputDirectory: you must set the absoluet path to extract videos to.
		this destination, for CouchPotato, must match the CouchPotato Renamer's, "from" directory.
		
	viii.[CouchPotato] & [SickBeard]: 
		Configure the remaining settings as describes in nzbToCouchPotato and nzbToSickBeard above.


2. In Deluge, enable the plugin in the Plugins menu in Preferences. 
	For the webUI; reopen the Preferences menu for the Execute plugin to be available.
	Note: After enabling this plugin Deluge may require restarted for it to work properly.
	The events Torrent Complete should be selected and the full path to the script entered 

		/usr/local/deluge/nzbToMedia/TorrentToMedia.py
	
3. Output from TorrentToMedia will be logged where the scripts reside, in a file called "postprocess.log"