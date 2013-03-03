# Rename the .sample file to autoProcessMedia.cfg and edit config parameters as described here.

## [CouchPotato]

category = this should match the category passed to the downloader by CouchPotatoServer

        movie

outputDirectory = /abs/path/to/complete/movies

apikey = Enter the api key used for CouchPotatoServer. Found in CouchPotatoServer->settings->general (addvanced setting)

host = localhost

port = 5050

username = Set this to the user name required to log on to the CouchPotatoServer web GUI. (optional)

password = Set this to the password required to log on to the CouchPotatoServer web GUI. (optional)

ssl = Set this to "1" if you access CouchPotatoServer via ssl (https) otherwise leave this as "0" for http.

web_root = Set this to the web_root value specified in CouchPotatoServer for Apache Reverse Proxy. (optional)

delay = 65

method = renamer

    * method "renamer" is the default which will cause CouchPotatoserver to move and rename downloaded files as specified in the CouchPotatoServer renamer settings. This will also add the movie to the manage list and initiate any configured notifications. In this case your nzb client must extract the files to the "from" folder as specified in your CouchPotatoServer renamer settings. Renamer must be enabled but automatic scan can be disabled by setting "Run Every" to "0".

    * method "manage" will make CouchPotatoServer update the list of managed movies if manager is enabled but renamer is not enabled. In this case your nzb client must extract the files directly to your final movies folder (as configured in CouchPotatoServer manage settings) and Manage must be enabled.

delete_failed = Set this to "1" if you want this script to delete all files and folders related to a download that has failed. setting this to "0" will not delete any files. note. this is not given as an option for SickBeard since the failed_fork in SickBeard supports this feature.


## [SickBeard]

category = this should match the category passed to the downloader by SickBeard

        tv

outputDirectory = /abs/path/to/complete/tv

host=localhost

port=8081

username = Set this to the user name required to log on to the SickBeard web GUI. (optional)

password = Set this to the password required to log on to the SickBeard web GUI. (optional)

ssl = Set this to "1" if you access SickBeard via ssl (https) otherwise leave this as "0" for http.

web_root = Set this to the web_root value specified in SickBeard for Apache Reverse Proxy. (optional)

watch_dir = Should be the same as outputDirectory. Only needed for manual run, or if SickBeard and the downloader are on different systems. (optional)

failed_fork = Set this to "1" if you are using the failed fork branch. Otherwise set this to "0". (optional)

## [Torrent]

clientAgent = Set to whatever torrent client you use.
        Supported values: utorrent, transmission, deluge, other

useLink = useLink - Set to true or false depending on if you want to use hardlinks (uTorrent) 

minSampleSize = Minimum required size to consider a file not an sample file (in MB, eg 200)

categories = Complete list of categories/labels used in your downloader.
        music,music_videos,pictures,software

uTorrentWEBui = http://localhost:8090/gui/

uTorrentUSR = your username

uTorrentPWD = your password

compressedExtentions = .zip,.rar,.7z,.gz,.bz,.tar,.arj

mediaExtentions = .mkv,.avi,.divx,.xvid,.mov,.wmv,.mp4,.mpg,.mpeg,.vob,.iso

metaExtentions = .nfo,.sub,.srt,.jpg,.gif