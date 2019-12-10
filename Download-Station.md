# Edit
The temporary ENVIRONMENT VARIABLE in Download Station (which is basically Transmission under the hood with a few Synology changes) is "TR_TORRENT_DIR". This variable does not represent the final destination/location as specified in the GUI. The incorrect variable returned prevents post processing. You may see something similar to this in nzbToMedia logs:  "ENVIRONMENT: TR_TORRENT_DIR: /var/services/download/1877/DOWNLOAD_TR_TMP_DIR" 

# Python
`/bin/python` can be symlinked to `/volume1/@appstore/python3/bin/python3.5` which should be downloaded from the @appstore 
**Note: Some functions of DSM 6.2.2-24922 Update 4 and below still require python 2.7 i.e. deleting shared folders from the GUI, so you may need to change this back occasionally**

To link to the latest version of python 3:
```
cd /bin
rm python
ln -s /volume1/@appstore/python3/bin/python3 python
```
To link back to the original DSM version of python 2.7
```
cd /bin
rm python
ln -s python2 python
```

# Download Station

If you are using Download Station on your Synology, perform the following steps to configure postprocessing for "TorrentToMedia.py":

### 1. Configure autoProcessMedia.cfg
Copy new config file from sample (skip this step if you already have autoProcessMedia.cfg)
Copy the autoProcessMedia.cfg.sample to a new file called `autoProcessMedia.cfg` and edit the parameters:

### `[Torrent]`

**i.** First step is to set the torrent client you are using. This tells the script which variables to expect when the script is called. 

    clientAgent = transmission

Note Download Station is using transmission under the hood.

**ii.** useLink - Set to hard for physical links, sym for symbolic links, move to move, and no to not use links (copy). For example:

    useLink = move 

**iii.** Other categories/labels defined for your downloader. Does not include CouchPotato, SickBeard, HeadPhones, Mylar categories. (make sure Tranmission downloads to categories (Like TV) otherwise nzbtomedia does not know the category & how to process)

    categories = music,music_videos,pictures,software

**iv.** This needs to be where the folder that all the separate applications (Couchpotato, etc.) watch for new content. Category will be added on the end before the content is moved.

    outputDirectory = /abs/path/to/complete/

**v.** Transmission 
* TransmissionHost = localhost
* TransmissionPort = 9093
* TransmissionUSR = 
* TransmissionPWD = 


### `[Extensions]`

**i.** This next setting tells the script which file extensions you want to identify and extract. The usual settings are pretty safe.

    compressedExtentions: .zip,.rar,.7z,.gz,.bz,.tar,.arj

**ii.**  This setting lists all the media files you want to be processed. The default settings are usually pretty safe.

    mediaExtentions: .mkv,.avi,.divx,.xvid,.mov,.mp4,.mpg,.mpeg,.vob,.iso #(.wmv removed due to corrupt spam)

**iii.** This setting lists all the other file extensions you want to be processed. Any other extensions will be ignored and cleaned up.

    metaExtensions: .nfo,.sub,.srt,.jpg,.gif

### 2. Check if the transmission settings file that Download Station is using is present
`ls /usr/syno/etc/packages/DownloadStation/download` here you should see `settings.json`. If you don't see this file you should start a torrent download with Download Station and then the file will be created.

### 3. Stop Download Station from removing the settings file when it's stopped
Download Station will remove the transmission settings each time it is stopped (manually or in package center). 

**i.** Edit the start-stop-status script that is used for Download Station:

`vi /var/packages/DownloadStation/scripts/start-stop-status`

**ii.** Find the line where the settings.json file is removed and comment it out so that it looks like this:

`#  rm ${PACKAGE_DIR}/etc/download/settings.json`

### 4. Stop Download Station via package center

### 5. Configure the settings.json to execute the TorrentToMedia.py script

Edit settings.json: `vi /usr/syno/etc/packages/DownloadStation/download/settings.json`
		
    "script-torrent-done-enabled": true, 
    "script-torrent-done-filename": "/path/to/TorrentToMedia.py",

### 6. Start Download Station via package center

### 7. Enable Download Station AppArmor profile (DSM 5.1 and above) to execute scripts when a torrent completes 

**i.**  Edit the Download Station AppArmor profile.

`vi /var/packages/DownloadStation/target/apparmor/pkg_DownloadStation`

**ii.**  Add TorrentToMedia.py and any script dependent path(s) to the AppArmor profile so dependencies can be executed. e.g. nzbToMedia scripts, git, python, ffmpeg. 

```
#transmissiond
 
        /volume*/@appstore/nzbToMedia{,**} rwux,                                                       
        /usr/local/bin/{,**}     rix,                                                          
```

**iii.** Restart AppAmor to ensure new profile settings are applied.
```
/usr/syno/etc.defaults/rc.sysv/apparmor.sh stop
/usr/syno/etc.defaults/rc.sysv/apparmor.sh start
```

### Notes
Output from TorrentToMedia will be logged in a file called "nzbToMedia/logs/nzbtomedia.log".


# AppArmor

On DSM 5.1 and above, AppArmor will prevent Download Station from executing scripts unless all executable paths and dependencies are listed in 
`/var/packages/DownloadStation/target/apparmor/pkg_DownloadStation`

Depending on your environment, it may be difficult to determine exactly where the script may fail and exit should a path not be listed in this profile. To troubleshoot the issue, you can try the following...

**i.** On Synology DSM, go to: Main Menu >> Support Centre >> Log Generation >> System >> Generate logs. This will download 'debug.dat'.

**ii.** Rename 'debug.dat' to 'debug.tar' and extract the compressed files. 

**iii.** Open the uncompressed files in a text editor (e.g. TextWrangler) and view /dsm/var/log/apparmor.log and search for profile="/volume*/@appstore/DownloadStation/sbin/scheduler" DENIED logs.

e.g. An `apparmor="DENIED"` log that shows `name="/volume1/@apstore/nzbToMedia/TorrentToMedia.py"` can be resolved by adding the following to `/var/packages/DownloadStation/target/apparmor/pkg_DownloadStation`

```
#transmissiond

           /volume*/@appstore/nzbToMedia/{,**} rix,  
```

### Notes
Using a wildcard at this path level provides access for all executables within subfolders of  `/volume1/@appstore`. You can lock down specific paths or files by providing absolute paths which will provide extra security.