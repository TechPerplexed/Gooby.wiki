As of Gooby v2.1.3, upload statistics are logged to review your uploads for any time period. For now this is a manual feature, so if you need insight in your Google API usage, follow along.

## Install Q-Text

In order for the statistics to show up correctly, you need to install Q-Text. Past the following lines:

```
cd /opt
sudo wget https://github.com/harelba/packages-for-q/raw/master/deb/q-text-as-data_1.7.1-2_all.deb
sudo dpkg -i q-text*
cd ~
```

## Create files

Next, create two files in your ~/bin folder:

`nano ~/bin/api`

Paste the following:

`#!/bin/bash`
`apicheck "1 day ago"`

Save with **Ctrl-O**, **Ctrl-X**. Make executable:

`chmod +x ~/bin/api`

Then create another file:

`nano ~/bin/apicheck`

Paste the following:

`#!/bin/bash`
`source /opt/Gooby/menus/variables.sh`
`source $CONFIGS/Docker/.env`

`x=$(date --date="${1}" '+%F %H:%M:%S')`

`echo Since ${x}`
`echo -n "Gigabytes:  "`
`q -f "1=%4.4f" -d, "select sum(c4)/1024.0/1024/1024 as GB from ${LOGS}/api.log where c1>'$x' and c2='START'"`
`echo -n "Files:      "`
`q -d, "select sum(c3) as FILES from ${LOGS}/api.log where c1>'$x' and c2='START'"`

Save with **Ctrl-O**, **Ctrl-X**. Make executable:

`chmod +x ~/bin/apicheck`

## Check statistics

The following new commands now exist:

`api`

`apicheck "last week"`

(or any description of a past date).  In this example, it will show you how much you transferred from a week ago until now.

For API, it just shows you the amount of bandwidth and files copied in the last 24 hours
For apicheck, you use it like "