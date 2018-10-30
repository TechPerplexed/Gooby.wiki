# Installing Plugins
Since Gooby is running in docker containers Plex Plug-ins folder has moved from the standard location to a custom location within Gooby. But fear not, you can still install cool plugins like [Sub-Zero](https://github.com/pannal/Sub-Zero.bundle) or [Trakt Scrobbler](https://github.com/trakt/Plex-Trakt-Scrobbler)

The new location is
`/var/local/Gooby/Plex/Library/Application Support/Plex Media Server/Plug-ins`

To install a plugin make sure that you copy the `.bundle` into the above folder **instead** of whatever folder a guide might tell you. Ohh and remember to restart your Plex-server.