It is possible to run the dashboard and headless client together on an unRAID server using the full Docker route from [[Running the dashboard with Docker]]. The native headless client method is not supported.

You will need the [Docker Compose Manager](https://forums.unraid.net/topic/114415-plugin-docker-compose-manager/) plugin, which can be installed easily via [Community Applications](https://forums.unraid.net/topic/38582-plug-in-community-applications/).

Once you have the plugin installed, go to the **Docker** tab and click the **Add New Stack** button at the bottom of the page. Give it any name, then click the gear icon next to the stack name to bring up several options. Click **Edit Stack** and copy/paste the contents of [this sample Docker Compose file](https://raw.githubusercontent.com/glitchfur/NeosVR-Headless-WebUI/master/docker-compose.docker.yml) into the text area. You will need to change the environment variables `STEAMBETA`, `STEAMBETAPASSWORD`, and `STEAMLOGIN` in order to obtain the headless client.

Now the main caveat: You will also need to change the location of the volume mounts on the host so that this configuration will work on unRAID.

## The Problem

_You can skip to [The Solution](#the-solution) if you don't necessarily care about this._

By default, Docker Compose Manager stores `compose.yml` somewhere on the USB device that unRAID boots from. The sample Docker Compose file mounts directories relative to this file, so it will look for the `instance` folder, `autostart.json`, etc. on your USB drive.

The Docker container for the web dashboard runs as user ID 1000. The problem is that the configuration files on your USB drive _are owned by root_ and can't be read or written to by the container. Furthermore, because the USB drive is FAT32 formatted and has no concept of Linux file ownership and permissions, you cannot change ownership of these files.

## The Solution

**Short answer:** Create a directory on one of your shares to house your files, change the ownership, and edit the `compose.yml` file to point to this new location.

**Long answer:** Your shares (on your disks), unlike your USB drive, are XFS formatted (by default) which is a proper Linux filesystem and understands how to handle file ownership and permissions. So at the beginning of the [[Docker guide|Running the dashboard with Docker]], when it tells you to create a directory to house your files, do this on one of your shares and note its location. (Ex. `/mnt/user/appdata/webui`)

Your files/folders will go in this directory, mainly: `Config/`, `Logs/`, `instance/`, and `autostart.json`.

Once you have everything set up, open a terminal on your unRAID box and change the ownership of the directory you just made:

```
root@Tower:~# cd /mnt/user/appdata/
root@Tower:/mnt/user/appdata# chown -R 1000:1000 webui/
```

There will almost certainly be no user on your unRAID box with the user ID 1000, but that doesn't matter. It only matters to the container. Besides: `root` is the only management user you can have anyway, which also means file ownership and permissions don't matter to you regardless. You'll be able to edit these files no matter who owns them.

Finally, edit the volumes listed in `compose.yml`. There are four of them. Change all the host paths to be the absolute path of the directory you just created. It should look something like this afterwards:

![Screenshot showing an edited sample Docker Compose file](unraid.png)

Once that is completed, you should be able to click the **Compose Up** button to bring up all the containers at once and have a working dashboard setup, along with a headless client.
