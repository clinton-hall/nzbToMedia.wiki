See [here](https://github.com/clinton-hall/nzbToMedia/wiki/Failed-Download-Handling-%28FDH%29#sick-beard-and-its-forks) for more information about Sick Beard forks.

These are the various known forks and the "fork" parameter to use.

Attempts to auto-detect the correct SickBeard fork for you. RECOMMENDED SETTING<br>
fork=`auto`

The standard version of SickBeard that doesn't support failed handling.<br>
fork=`default`

Supports failed handling.<br>
fork=`failed`

Supports failed handling and allows SickBeard to handle all unrar and linking etc.<br>
fork=`failed-torrent`

Supports failed handling and allows SickBeard to handle all unrar and linking Plus More.<br>
These forks all use user/pass to connect.<br>
fork= `medusa`, `sickgear`, `sickchill`, or `sickrage`

Supports failed handling and allows SickBeard to handle all unrar and linking Plus More.<br>
These forks all connect via api.<br>
fork= `medusa-api`, `sickgear-api`, or `sickchill-api`

## Manual entry based on known forks... 
### (seriously though, try `auto` first)

### [midgetspy/Sick-Beard](https://github.com/midgetspy/Sick-Beard)
fork=`default`

### [SickRage/SickRage](https://github.com/SickRage/SickRage)
fork=`sickrage`

### [SickChill/SickChill](https://github.com/SickChill/SickChill)
fork=`sickchill` or `sickchill-api`

### [SickGear/SickGear](https://github.com/SickGear/SickGear)
fork=`sickgear` or `sickgear-api`

### [pymedusa/Medusa](https://github.com/pymedusa/Medusa)
fork=`medusa`, `medusa-api` or `medusa-apiv2`
medusa-apiv2 supports async postprocessing. For more info: ([wiki](https://github.com/pymedusa/Medusa/wiki/NZBtoMedia#fork--medusa-apiv2))

### mr-orange/Sick-Beard	
[ThePirateBay Branch:](https://github.com/coach0742/Sick-Beard)
fork=`failed-torrent`

[Pistachitos Branch:](https://github.com/Pistachitos/Sick-Beard)
fork=`failed-torrent`

### [thorli/Sick-Beard](https://github.com/thorli/Sick-Beard)				
fork=`failed`

### [Tolstyak/Sick-Beard](https://github.com/hugepants/Sick-Beard)
fork=`failed`