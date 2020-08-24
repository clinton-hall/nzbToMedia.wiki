Welcome to the nzbToMedia wiki!

These pages are open for editing by the community. Please look here for details on how to configure and link the various applications for efficient postprocessing of your media.

**Please Note:**

For NZBs - These scripts can be run as **EITHER** 
* 1 script `nzbToMedia.py` for all categories, **OR**
* multiple scripts for multiple categories e.g. `nzbToSickBeard.py` for category `tv`
Please do not try running both scripts simultaneously. They do the same, it just depends on how you want to configure your downloader to trigger them.

**[New Features that need testing](https://github.com/clinton-hall/nzbToMedia/wiki/Testing)**

If you find any problems with the information presented, have a clearer method of presenting the information, or want to share the configuration you use, please create pages or otherwise edit as needed.

# Installation

* [Installation instructions](https://github.com/clinton-hall/nzbToMedia/wiki/installation)
* [Edit autoProcessMedia.cfg](https://github.com/clinton-hall/nzbToMedia/wiki/autoProcessMedia.cfg)
* [Switching branches](https://github.com/clinton-hall/nzbToMedia/wiki/Branches)

# Downloaders

### usenet

* [SABznbd](https://github.com/clinton-hall/nzbToMedia/wiki/sabnzbd)
* [NZBGet](https://github.com/clinton-hall/nzbToMedia/wiki/nzbget)

### torrent

* [Deluge](https://github.com/clinton-hall/nzbToMedia/wiki/deluge)
* [µTorrent](https://github.com/clinton-hall/nzbToMedia/wiki/utorrent)
* [Transmission](https://github.com/clinton-hall/nzbToMedia/wiki/transmission)
* [rTorrent](https://github.com/clinton-hall/nzbToMedia/wiki/rtorrent)
* [qBittorrent](https://github.com/clinton-hall/nzbToMedia/wiki/qbittorrent)
* [Download Station (Synology)](https://github.com/clinton-hall/nzbToMedia/wiki/Download-Station)
* [vuze](https://github.com/clinton-hall/nzbToMedia/wiki/vuze)

**The following downloaders have been confirmed to work with these scripts in Linux**

SABnzbd, NZBGet, Deluge, Transmission, µTorrent, rTorrent, Download Station

**The following downloaders have been confirmed to work with these scripts in Windows**

SABnzbd, NZBGet, µTorrent, Deluge, vuze

Note for Deluge: Win 8 must run in "desktop mode" not "application mode".

# Media Tools

__Comic Book Automation__
* [Mylar](https://github.com/clinton-hall/nzbToMedia/wiki/Mylar)

__Game Automation__
* [Gamez](https://github.com/clinton-hall/nzbToMedia/wiki/Gamez)

__Book Automation__
* [LazyLibrarian](https://gitlab.com/LazyLibrarian/LazyLibrarian)

__Movie Automation__
* [CouchPotatoServer](https://github.com/clinton-hall/nzbToMedia/wiki/couchpotato)
* [Radarr](https://github.com/clinton-hall/nzbToMedia/wiki/radarr)
* [Watcher3](https://github.com/clinton-hall/nzbToMedia/wiki/watcher3)

__Music Automation__
* [HeadPhones](https://github.com/clinton-hall/nzbToMedia/wiki/HeadPhones)

__TV Automation__
* [Medusa](https://github.com/pymedusa/Medusa/wiki/NZBtoMedia)
* [SickBeard](https://github.com/clinton-hall/nzbToMedia/wiki/sickbeard)
* [SickChill](https://github.com/clinton-hall/nzbToMedia/wiki/sickchill)
* [SickGear](https://github.com/clinton-hall/nzbToMedia/wiki/sickgear)
* [SickRage](https://github.com/Sickrage/Sickrage/wiki/NZBtoMedia)
* [Sonarr](https://github.com/clinton-hall/nzbToMedia/wiki/Sonarr)

If you are running multiple instances of any of these tools, look [here](https://github.com/clinton-hall/nzbToMedia/wiki/Multiple-Servers)

* [Plex Library Update](https://github.com/clinton-hall/nzbToMedia/wiki/Plex)

## Required Software and Dependencies

#### Torrent extraction in Windows

* [7zip](http://www.7-zip.org/download.html) is supplied as standard with this repository.

#### Torrent extraction in Linux

* "unrar", "unzip", "tar", "7zr"
* "7zr" is available from the p7zip package. Available on Optware or in your default Package Manager.

#### Transcoding and Video Corruption Checks

* [ffmpeg installation](https://github.com/clinton-hall/nzbToMedia/wiki/Transcoder)
* 7zr (7zip/p7zip) is required for transcoding/ripping DVD image files.

## Example Directory Structure

*  [Windows](https://github.com/clinton-hall/nzbToMedia/wiki/windows)
*  [Linux](https://github.com/clinton-hall/nzbToMedia/wiki/linux)