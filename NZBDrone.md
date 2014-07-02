### NZBDrone

The following must be configured in NZBDrone:

1. Settings -> Download Client -> Download Clients (Add `+`)

        i.   Select the Usenet downloader you use. `Nzbget`, `Sabnzbd`. 

        ii.  Name = `NZBGet` or `SABnzbd`

        iii. Enable = `Yes`
	
	iv.  HOST = the url/host for your download client. `localhost`

        v.   Port = The port used to access your download client. `6789`, `8080`

        vi.  API Key (SABnzbd) = The api key used by SABnzbd (Found in sabnzbd -> config -> general -> SABnzbd Web Server)

	vii. Username = The username required to log in to your download client's web GUI.
	
	viii.Password =  The password required to log in to your download client's web GUI.
	
	ix.  Category = A category that is used by your download client (e.g. `TV`, `series`, or `SickBeard`)

        x.   Use SSL = `No` if you access your download client via http. `Yes` if you use https.
	
2. Settings -> Download Client

	i.   Completed Download Handling = No
	
	ii.  Drone Factory = Set this to an empty folder.
            - Do not set this to the /download/Complete/tv directory or the outputDirectory 
	
	iii. Drone Factory Interval = `0`


1. Settings -> Media Management
	
	i.   Rename Episodes = Yes
	
	    - The naming must be specified as per user choice. 
	
	    - This naming will be applied to all shows processed via the postprocess script. 