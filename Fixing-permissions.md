Permissions can sometimes cause problems ie. if Sonarr/Radarr are not moving files into place or if Deluge does not start downloading because of lack of permission. Luckily there is a simple fix if SystemClean does not work (Menu: E, C)

The universal command is to `chown` the folder causing problems.

### Sonarr/Radarr
If you got issues with Sonarr/Radarr not moving files, you can fix the permissions with: `sudo chown -R $USER:$USER $HOME /mnt/google/`. Be aware that this might take a long time if you have a lot of files/folders in your Gdrive.

### Deluge
If Deluge cannot access the Download folder, it can be because of permission (+ a thousand other reasons). Permissions can be fixed by: `sudo chown -R $USER:$USER $HOME /mnt/uploads` and then `sudo ln -s /mnt/uploads/Downloads $HOME/Downloads` to ensure that the symlink to the Download folder is in place. Remember to set the right download folder in [Deluge settings](https://github.com/TechPerplexed/Gooby/wiki/Deluge)