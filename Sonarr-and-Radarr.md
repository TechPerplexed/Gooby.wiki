## Media folder / Root folder
The default Media / Root folder in Sonarr/Radarr is:

`/Media`

Make sure to use this folder when you add new content or import existing content.

## Setting up Indexers from Jackett
When adding an indexer to Sonarr/Radarr from Jackett you need to amend the Torznab url.
You should change the beginning of the url as highlighted below:

From: `https://jackett.your-domain.com`/api/v2.0/indexers/**torrentleech**/results/potato/

To: `http://jackett:9117`/api/v2.0/indexers/**torrentleech**/results/torznab/

In this example the indexer is **TorrentLeech**. The above URL given by Jackett would be different depending on the indexer you add. Note that you should use http, not http**S** since this is internal network communication and Let's Encrypt would not work
