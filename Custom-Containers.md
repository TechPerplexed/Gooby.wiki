Gooby may be useful to your basic needs, but then you might want to add a container that Gooby doesn't offer.

You will be surprised to learn that the heart of your entire installation consists of one file - yes, you read that correctly - one single file. That file is called docker-compose.yaml and can be found in your /var/local/Gooby/Docker folder.

This one single file is made up with several components, each of which represents a container. You can find these components here: https://github.com/TechPerplexed/Gooby/tree/master/scripts/components

# Ready made containers

Gooby offers a number of containers for self installation (they are not provided in the menu). If you see one that you need, simply copy the file into your components folder, e.g.

Lidarr:

`sudo rsync -a /opt/Gooby/scripts/components/54-lidarr.yaml /var/local/Gooby/Docker/components`

SABnzbd:

`sudo rsync -a /opt/Gooby/scripts/components/33-sabnzbd.yaml.yaml /var/local/Gooby/Docker/components`

Radarr4k:

`sudo rsync -a /opt/Gooby/scripts/components/51-radarr4k.yaml /var/local/Gooby/Docker/components`

# How to create new containers

You can in fact add any container you want, provided the developers offers a Docker solution. Here is a brief tutorial of how you can add your own.

## Radarr 4K

Let's start with an easy one - Radarr. I have had requests for a second version of Radarr to create a separate library for 4K movies. Although the container has been added an you can simply copy it using the method above, here is what thought process is involved in creating a custom container.

Pick an existing component to study and adapt. Fortunately, there already is a component for Radarr available:
https://github.com/TechPerplexed/Gooby/blob/master/scripts/components/50-radarr.yaml

Here are the changes you need to make:

![Radarr4K adaptations](https://1.bp.blogspot.com/-kvMMRX_Z_XI/W9tMmyIwswI/AAAAAAAIHSQ/4QGzV8UvO88ULchJWO93L6RR4XZjSLTKQCLcBGAs/s1600/Screenshot%2B2018-10-31%2B09.28.54.png)

You want to change basically every instance where it mentions radarr/Radarr to radarr4k/Radarr4K - so that Docker knows this is a separate container.

You also want to change the port #, because otherwise the two containers would fight over the one port. Any unused port is fine, so let's just take the original 7878 and change one digit: 7879.

The only instance of "radarr" you do **not** want to change is the image itself (this line: `image: lsiodev/radarr`) because `lsiodev/radarr` is the official name provided by the creators of Radarr. As far as I know there is no radarr4k image!

Lastly, you will need to forward the newly created port 7879 to the port Radarr requires, which is 7878. This can be done by adding two lines:

`    ports:`
and
`      - 7879:7878`

Thus:

![Radarr port change](https://1.bp.blogspot.com/-LLpR_QIAymc/W9tN-A1CtDI/AAAAAAAIHSc/nRoCEpARXisGApIOr-TaxLPmpU48hTJDACLcBGAs/s1600/Screenshot%2B2018-10-31%2B11.24.59.png)

Here is a link to the complete file for you to study (or copy, if you wish): https://github.com/TechPerplexed/Gooby/blob/master/scripts/components/51-radarr4k.yaml

Now, that you have your finished Radarr4K version, you need to drop (or create) this file in the components folder of your Gooby installation:
`nano /var/local/Gooby/Docker/components/51-radarr4k.yaml` (or any editor you wish to use).

When the file is created, start Gooby and run a System Cleanup from the menu (option E - choice C). Voila... your new container has been created and ready to use!

You can reach your new application through radarr4k.yourdomain (remember to set the A record with your registrar!)

## Adding other apps

This is really how you can add any container you want... such as rTorrent, Lidarr, or even your Football pool score app if there is one available for Docker, you name it!

You will need to adapt the official docker (or if you are lucky, ready made Compose) image to fit into the existing Gooby setup (the easiest way would be to pick an image closest to the app you want to add, for example if you wish to add rTorrent, Deluge is the one to study) - beyond that, you can probably find all the information you need on the application's website or forum.

Have fun experimenting!