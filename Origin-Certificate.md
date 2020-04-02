For optimum security and application safety, you might consider creating an Origin certificate.

## CloudFlare

I can't recommend CloudFlare enough, which is a free service to enhance your website. If you don't use Cloudflare yet (and why don't you?) 😄 you can read the [CloudFlare support page](https://support.cloudflare.com) which will show how to set up CloudFlare for your domain.

Once you are set up with CloudFlare, head over the crypto tab:

![Crypto](https://4.bp.blogspot.com/-iXAbW5_coXw/W9z3bM8lcAI/AAAAAAAIHTI/t4n1ee-3tZMk9ZxJxFIOmeBTH36ujvDawCLcBGAs/s1600/Screenshot%2B2018-11-02%2B17.34.51.png)

Then click Create Certificate next to Origin Certificate:

![Origin](https://3.bp.blogspot.com/-Ey8uo6g9Ulg/W9z3bZmMl7I/AAAAAAAIHTQ/uCO_r9HFYQ0zxVupMSvpk-XgM5fPL05dACLcBGAs/s1600/Screenshot%2B2018-11-02%2B17.35.05.png)

Leave all settings the default and click Next:

![Create](https://4.bp.blogspot.com/-odUIHHdQad0/W9z3bVEe6EI/AAAAAAAIHTM/eRTpsBtGeFc8LyJzgimvFtpnX5MvG_sBwCLcBGAs/s1600/Screenshot%2B2018-11-02%2B17.35.16.png)

## Creating the certificate in PuTTY

Copy the complete content of the Origin Certificate field and paste this into a file in PuTTY that you name "cert.pem"

`nano cert.pem`

Save this file by typing Ctrl-O, Enter, Ctrl-X.

Do the same with the private key, copy the content and paste this in PuTTY in a file named "private.key".

`nano private.key`

Save this file as well. Then create your certificate by typing:

`openssl pkcs12 -inkey private.key -in cert.pem -export -out origin.pfx`

You will be asked for a password, enter a password that you can remember 😸 

You now have a file named "origin.pfx" in your home folder.

Lastly, you will need to tell Plex and/or Emby that you now have a custom certificate.

## Configuring Plex

Copy the file you just created to your Plex installation:
`cp origin.pfx /var/local/Gooby/Plex`

In the Plex app, go to your network settings and click advanced.

Under "Custom certificate location" enter
`/config/origin.pfx`

Enter the password you created in "Custom certificate encryption key".

Finally, enter plex.yourdomain in "Custom certificate domain".

![Plex](https://2.bp.blogspot.com/-CLmo_VB5JCc/W9z6RZWObOI/AAAAAAAIHTk/nIhli6l2k2cx6gRyfaS3ifkyvlNL93oaACLcBGAs/s1600/Screenshot%2B2018-11-02%2B18.29.26.png)

Congratulations, Plex is now fully certified!

## Configuring Emby

Copy the file you just created to your Emby installation:
`cp origin.pfx /var/local/Gooby/Emby`

Under the Advanced Settings in Emby, scroll down to Public Port Number and set it to
`80`

Public https port number should be
`2096`

Type your emby.yourdomain in External domain,

Custom ssl certificate path should point to
`/config/origin.pfx`

And enter your Certificate password.

Make sure Secure connection mode is set to "Required for all remote connections."

![Emby](https://2.bp.blogspot.com/-YlOq9KtTVCw/W9z7REbRchI/AAAAAAAIHTs/M0LUR9CBB5UPucIYC_kCUfckOWXQQ2ahgCLcBGAs/s1600/Screenshot%2B2018-11-02%2B18.34.13.png)

If you wish, you can delete the three files in your home folder:
`rm cert.pem`, `rm private.key` and `rm origin.pfx`.

## Configuring Jellyfin

Copy the file you just created to your Jellyfin installation:
`cp origin.pfx /var/local/Gooby/Jellyfin`

Under the Networking Settings in Jellyfin, scroll down to Public Port Number and set it to
`80`

Public https port number should be
`2053`

Type your jellyfin.yourdomain in External domain,

Custom ssl certificate path should point to
`/config/origin.pfx`

The rest of the instructions are identical to Emby.