# Mylar Postprocessing for comics is supported.

By Default Mylar will force the category, priority, and PostProcess script when sending an NZB to SABnzbd.
Therefore SABnzbd will try to run the script "ComicRN.py"

To use nzbToMylar:

1. Create a copy of, or link to, nzbToMylar in sabnzbd's default scripts folder
2. stop Mylar
3. open Mylar's config.ini
4. modify line to match: post_processing_script = nzbToMylar.py
5. restart Mylar

[Mylar Site](https://github.com/evilhero/mylar)