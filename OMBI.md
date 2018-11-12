## Connecting to Plex
Go to Settings -> Media Server -> Plex

If you logged in with you Plex credentials you should be able to "Load Servers" after filling in "Username and Password" - Plex user and password that is.

However, you **might** need to adjust the connection setting to enable OMBI to communicate with Plex, so here we go:

* **Server Name**: Leave it or give it any name
* **Hostname or IP**: plex
* **Port**: 32400
* **SSL**: Check the box (Yes)
* **Plex Authorization Token**: Should be filled in automatically when you use your Plex credentials, but ifyou encounter issues connecting to Plex, you can ensure that you've got the right token please follow this Plex Support guide: [Finding an authentication token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)
* **Machine Identifier**: Should be filled in automatically when you use your Plex credentials, but if you encounter issues connecting to Plex, go to your Plex web interface (https://plex.your-domain.com) and click Settings. In your browser URL you will be able to see the string like:
`/index.html#!/settings/server/r1mtgqwjhhqltlz1bsmbkenlmux16ehLbtteldqv/`. In this example the Machine identifier is: `r1mtgqwjhhqltlz1bsmbkenlmux16ehLbtteldqv`

The rest should be simple. Load the libraries and "Submit" to save the server connection

## Connecting to Sonarr
Go to Settings -> TV -> Sonarr

* **Enable**: Check to enable 
* **Sonarr Hostname or IP**: sonarr
* **Port**: 8989
* **Sonarr API Key**: Copy this from Sonarr (https://sonarr.your-domain.com) -> Settings -> General -> API Key
* **SSL**: Leave unchecked
* **Sonarr Base Url**: Leave empty

That's it. Now you can connect and grab the rest of the settings such as Quality profiles, Root folder etc.

## Connecting to Radarr
Go to Settings -> Movies -> Radarr

* **Enable**: Check to enable 
* **Radarr Hostname or IP**: radarr
* **Port**: 7878
* **Radarr API Key**: Copy this from Radarr (https://radarr.your-domain.com) -> Settings -> General -> API Key
* **SSL**: Leave unchecked
* **Radarr Base Url**: Leave empty

That's it. Now you can connect and grab the rest of the settings such as Quality profiles, Root folder etc.