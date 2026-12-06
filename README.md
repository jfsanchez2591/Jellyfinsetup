# Jellyfinsetup
Setting up Jellyfin for the first time
Jellyfin setup took me on a journey. I originally tried to just to just pull the configuration using the 

```bash
sudo docker pull jellyfin/jellyfin
```

after that I ran the next 2 commands to give the jellyfin the needed some play to place it’s configuration and a cache for it:

```bash
sudo docker volume create jellyfin-config
sudo docker volume create jellyfin-cache
```

After doing this, got an error code “*service volume services.jellyfin.volumes.[3] is missing a mount target*” and “*service volume services.jellyfin.volumes.[4] is missing a mount target*”. Doing some searching on these errors it was pointing to the configuration just no be setup correctly to point to the videos I setup on the server a while back. I logged into my Portainer and the Jellyfin container was not setup at all. I used the image that was pull down previous and it tried starting it. When starting it in Portainer, it went straight to exit with code 139. Doing checking in on the error code it was the same as the exit code previously shown. So what to do at this point? I decide to remove the image and the container I created and decide to create the yaml file to spin up the container. Copied the yaml file down from the Jellyfin website and I thought I filled everything correctly. The yaml is as followed from the Jellyfin site:

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    # Optional - specify the uid and gid you would like Jellyfin to use instead of root
    user: uid:gid
    ports:
      - 8096:8096/tcp
      - 7359:7359/udp
    volumes:
      - /path/to/config:/config
      - /path/to/cache:/cache
      - type: bind
        source: /path/to/media
        target: /media
      - type: bind
        source: /path/to/media2
        target: /media2
        read_only: true
      # Optional - extra fonts to be used during transcoding with subtitle burn-in
      - type: bind
        source: /path/to/fonts
        target: /usr/local/share/fonts/custom
        read_only: true
    restart: 'unless-stopped'
    # Optional - alternative address used for autodiscovery
    environment:
      - JELLYFIN_PublishedServerUrl=http://example.com
    # Optional - may be necessary for docker healthcheck to pass if running in host network mode
    extra_hosts:
      - 'host.docker.internal:host-gateway'
```

After thinking I plugged in everything I forgot 3 important lines to edit which was me rushing a bit through the setup. I forgot to edit these first was:

```yaml
      - /path/to/config:/config
      - /path/to/cache:/cache
```

I had to first create the volumes at which I had to point Jellyfin to. Going through some more docs and searching online I found the commands to add the volumes

```bash
sudo docker volume create jellyfin-config
sudo docker volume create jellyfin-cache

```

After which I had to re-edit the path to where my .mp4 files were located. I made the mistake of missing a the capital for the directory I created called “Movies” and left it lowercase where setting up the yaml file. After these a few attempts of getting the container created properly I had Jellyfin up and running. Next part was getting the a method of moving movies over.

First logical method is getting a SMB share set up on the Fedora server. Making sure is installed with a good ol’:

```bash
 sudo dnf install samba
 sudo systemctl enable smb --now
 firewall-cmd --get-active-zones
 sudo firewall-cmd --permanent --zone=FedoraWorkstation --add-service=samba
 sudo firewall-cmd --reload
```

After is setting a user for the SMB share:

```bash
 sudo smbpasswd -a <username>
```

And creating the Share folder you would like to use:

```bash
mkdir /path/to/share
```

and editing the config to make sure it is set properly:

```bash
[share]
        comment = My Share
        path = /home/jane/share
        writeable = yes
        browseable = yes
        public = yes
        create mask = 0644
        directory mask = 0755
        write list = user
```

After we have to restart the service for the samba with:

```bash
sudo systemctl restart smb
```

 After this I attempted to connect with my Windows machine and I got a you do not have permissions to connect to this network address. Which got me stumped . I tried to recreate the password for the SMB share and made sure the path I created was had the proper permissions like all the documentation showed and not was off. I just redid I everything for permissions and I was about to connect but I could not copy anything into the folder or copy anything into it. I went down the ol rabbit hole of Samba before i ran the next set of commands:

```bash
ls -Zd /home/fallen/share
samba_share_t
sudo semanage fcontext -a -t samba_share_t "/home/fallen/share(/.*)?"
sudo restorecon -Rv /home/fallen/share
sudo dnf install policycoreutils-python-utils
sudo setenforce 0
sudo setenforce 1
```

After getting these another attempt at connecting to the share now it was working like a charm! I took all the files I had already gotten from using MakeMKV and moved the files over and they are all showing in my Jellyfin server. I also already have been using Tailscale as well and made sure it was connecting on my server and my phone. Once it showed my server, tested connect to my Jellyfin from outside of my environment and it worked without any issues! Now I will be looking for more physical media to watch more shows and movies without having to pay for steaming services now.
