# HeadPhones Postprocessing for music is supported.

Currently Headphones only supports SABnzbd. NZBGet and Torrent users must use the Black Hole method.
The following must be configured in Headphones:

# Configuring the Download Client
Settings -> Download settings

SABnzbd
i. SABnzbd Host = The url/host and port for your download client.
ii. SABnzbd Username = The username you use to login to your SABnzbd client
iii. SABnzbd Password = The password you use to login to your SABnzbd client
iV. SABnzbd API = The api key used by SABnzbd (Sabnzbd only: Found in sabnzbd -> config -> general -> SABnzbd Web Server)
v. SABnzbd Category = A category that is used by your download client (e.g. "music", or "Headphones")

Downloads
Music Download Directory (SABnzbd Only) = Full path where SAB downloads your music. e.g. /Users/name/Downloads/music


Settings -> Quality & Post Processing -> Post-Processing

i. Move downloads to Destination Folder = must be ticked

ii. Rename files = user choice. (option)

iii. Correct metadata = user choice. (option)

iv. Delete leftover files = user choice. (option)

v. Add album art jpeg to album folder = user choice. (option)

vi. Embed album art in each file = user choice. (option)

vii. Embed lyrics = user choice. (option)

viii. Path to Destination Folder = Edit to move files to final destination (i.e. /mnt/share/Music)

viv. Path to Lossless Destination = user choice. (optional)

Settings -> Post Processing -> Naming

The naming must be specified as per user choice.

This naming will be applied to all shows processed via the postprocess script.