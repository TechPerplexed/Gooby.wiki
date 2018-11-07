For regular use, the standard Rclone mount is probably more than efficient.

However if you find that you run into a lot of Google API bans, or if you crave a faster experience, you might consider switching to [MergerFS](https://github.com/trapexit/mergerfs).

## Installing MergerFS

On Ubuntu 18.04, MergerFS is more than likely installed already. If not, you can install it by typing

`sudo apt-get -y install mergerfs`

On older versions, such as Ubuntu 16.04, you will need to install MergerFS by typing the following:

`sudo wget https://github.com/trapexit/mergerfs/releases/download/2.24.2/mergerfs_2.24.2.ubuntu-xenial_amd64.deb -O /tmp/mergerfs.deb && sudo dpkg -i /tmp/mergerfs.deb`

## Stopping Services

To prevent problems (such as Plex suddenly deleting all your content because the mount is not there), I recommend you stop all containers first.

`docker stop $(docker ps -a -q)`

Stop and delete the existing Rclone service:

`sudo systemctl stop rclone.service && sudo systemctl disable rclone.service && sudo rm /etc/systemd/system/rclone.service && sudo systemctl daemon-reload`

## Preparing your services

Copy the MergerFS and alternative Rclone service to the right location:

`sudo rsync -a /opt/Gooby/scripts/rclonefs.service /etc/systemd/system/rclonefs.service && sudo rsync -a /opt/Gooby/scripts/mergerfs.service /etc/systemd/system/mergerfs.service`

Before you activate them, you will need to open those files:

`sudo nano /etc/systemd/system/rclonefs.service`

Change the User=$USER and Group=$USER to 
`User=yourname` and `Group=yourname`
where "yourname" is your username for your VPS.

![Service](https://4.bp.blogspot.com/-ALW7M_yz1aM/W95FPpRUjDI/AAAAAAAIHT8/Oay8fuygA8UwmsNra4U18_EAAlrl53zWQCLcBGAs/s1600/Screenshot%2B2018-11-03%2B15.59.48.png)

Save this file by typing Ctrl-O, Enter and Ctrl-X to exit.

Do the same with the MergerFS service:

`sudo nano /etc/systemd/system/mergerfs.service`

Make sure the folders exist and that your user has the correct privileges for them:

`sudo mkdir -p /media/Google && sudo mkdir -p /mnt/rclone && sudo mkdir -p /mnt/upload && sudo chown -R $USER:$USER /media && sudo chown -R $USER:$USER /mnt`

The next step is very important as well, you will need to open the following file:

`sudo nano /etc/fuse.conf`

Make sure you uncomment the “user_allow_other” command (remove the # before the line). It will look like this:

![Uncomment](https://3.bp.blogspot.com/-3NlnOxR5Nw0/W95FPqj6fPI/AAAAAAAIHT4/G5xPvH-slL0MNMNbiqxmfs7pEb28OBe8QCLcBGAs/s1600/Screenshot%2B2018-11-03%2B16.07.18.png)

Save this file as well.

## Starting services

You can start Rclone by typing:

`sudo systemctl enable rclonefs.service && sudo systemctl daemon-reload && sudo systemctl start rclonefs.service`

Then start MergerFS:

`sudo systemctl enable mergerfs.service && sudo systemctl daemon-reload && sudo systemctl start mergerfs.service`

Check if your drive is properly mounted:

`ls /media/Google`

If you don't see your Gdrive files here, retrace your steps... something went wrong!

## Creating cron job

Type the following to add the syncmount cron job:

`(crontab -l 2>/dev/null; echo "0,15,30,45 * * * * /opt/Gooby/scripts/cron/syncmount.sh > /dev/null 2>&1") | crontab -`

Make sure you ONLY use this command ONCE - or else you will end up with multiple identical lines (and problems)!

If you want to edit your cron job, type `crontab -e` to correct any mistakes in there.

## Move download location

Last of all, you will need to move the Downloads location to the new location and create a virtual link in your home folder:

`mv $HOME/Downloads/ /mnt/upload/Downloads/ && ln -s /mnt/upload/Downloads ~/Downloads`

## Bringing up your system

Now that everything is in place and working (hopefully), you can start Gooby and run a system refresh from the menu (option E - choice C)

Yes, this is a lot of work... but you'll be rewarded with a much faster service!