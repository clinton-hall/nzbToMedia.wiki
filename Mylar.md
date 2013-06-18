# Mylar Postprocessing for comics is supported.

Currently Mylar will force the category, priority, and PostProcess script when sending an NZB to SABnzbd.
Therefore SABnzbd will always try to run the script "ComicRN.py" 

A request has been made on the Mylar site to have this editable. But for now the solution is to either rename nzbToMylar.py to ComicRN.py or create a sym-link called ComicRN.py that points to nzbToMylar.py

Currently there is no issue with NZBGet and at this time the default ComicRN.py (supplied with Mylar) is not compatible with NZBGet v11+

[Mylar Site](https://github.com/evilhero/mylar)