This guide will walk you through two configuration scenarios, diverging when needed:

- **Docker container for web app, "native" headless client**: You have installed Steam and Mono yourself and you run the headless client on your own machine without a container. You'll have to install Python and run [**NeosVR-Headless-API**](https:///github.com/glitchfur/NeosVR-Headless-API)'s RPC server locally so the dashboard can control your headless client.
  - We'll call this _"native headless"_ throughout this guide.
- **Docker container for web app, Docker container for headless client**: This is the full Docker route. You don't need to install any dependencies other than Docker. The dashboard and headless client will both run containerized and communicate with each other internally. NeosVR-Headless-API provides a [custom package](https://github.com/glitchfur/NeosVR-Headless-API/pkgs/container/neosvr-headless-api) that bundles itself with [Shadow Panther](https://github.com/shadowpanther)'s [neosvr-headless](https://github.com/shadowpanther/neosvr-headless) containerized headless client which will be used for this configuration.
  - We'll call this _"Docker headless"_ throughout this guide.

No matter which you choose, this guide will show you how to set up one headless client running on the same host as the dashboard. More complex setups like controlling headless clients on other hosts will require changing of IPs where required.

## Pre-installation

If you're going the _native headless_ path, you first need to follow the instructions for [setting up an RPC server](https://github.com/glitchfur/NeosVR-Headless-API/wiki/Starting-a-remote-headless-client) in NeosVR-Headless-API's wiki. This will allow the dashboard to launch and control headless clients on your machine.

You will need to provide the `--host` parameter to make the RPC server listen on Docker's interface so that the dashboard container can connect to it. Usually, the IP of this interface is `172.17.0.1`. Yours could be different, so use `ip addr` to check that you're binding to the right interface.

You may find it beneficial to run the RPC server inside a `screen` session so you don't have to keep the session open while the server runs. Please start this RPC server now before continuing with the instructions.

## Installation

### Checklist

Check these items before proceeding with the instructions:

- Does the headless client work when launched by itself?
- Do you have a valid `Config.json` file you'd like to use already made?

If neither of these are true, please resolve them before continuing.

### Instructions

1. Create a directory to house all your files, ex. `WebUI` or `Headless`.

2. Depending on your configuration, download the appropriate Docker Compose file to your newly created directory, and rename it to `docker-compose.yml`:
- **Native headless:** [docker-compose.native.yml](https://raw.githubusercontent.com/glitchfur/NeosVR-Headless-WebUI/master/docker-compose.native.yml)
- **Docker headless:** [docker-compose.docker.yml](https://raw.githubusercontent.com/glitchfur/NeosVR-Headless-WebUI/master/docker-compose.docker.yml)

3. **Docker headless only:** Edit the `docker-compose.yml` file to fill in the Neos beta password for the headless client and your Steam login credentials.

4. Create a directory called `instance`.

5. **Docker headless only:** Create `Config` and `Logs` directories as well. Place your `Config.json` file for the headless in the `Config` directory now.  
> **Note:** At the moment the logs directory does not get passed to the headless client properly. You'll want to configure your `Config.json` to point to the `Logs` directory in the container like so:  
```
[...]
  "logsFolder": "/Logs",
[...]
```

6. Download the [example configuration file](https://raw.githubusercontent.com/glitchfur/NeosVR-Headless-WebUI/master/config_example.py) and place it in the `instance` directory. Rename the file to `config.py` and open it for editing. Change values as you see fit.

7. You must set `SECRET_KEY` in the configuration file to a random value. This is used for encrypting session cookies, so it is very important that you _keep this key secret_, hence the name. If you have Python installed, you can generate such a key easily with:  
```python
python -c 'import os; print(os.urandom(16))'
```  
Alternatively, generate a secret key using the container:  
```
$ docker-compose run --rm neosvr_headless_webui flask gen-secret-key
```  
This will also pull the container you'll need if you don't have it already.

8. Change `MANAGER_HOST` (set to `127.0.0.1` by default) to `manager-server`.

9. Download the [example auto start file](https://raw.githubusercontent.com/glitchfur/NeosVR-Headless-WebUI/master/autostart.sample.json) and rename it to `autostart.json`. This file determines what headless clients get started automatically when you start the dashboard. Edit this file to only include the native headless configuration or the Docker one, depending on your setup. You can also copy each object as many times as needed to spawn multiple headless clients.  
- **Native headless:** Make sure you edit the `neos_dir` and `config` paths to their correct locations.  
- **Docker headless:** Do not change either of these values.

10. It is now time to create the users that will need to be able to log into the dashboard. This is done from the command line, and we'll have to do it inside the container. The best way to do this is to temporarily create one and drop into a shell:  
```
$ docker-compose run --rm neosvr_headless_webui sh
```

11. Inside the container, initialize the database.  
```
$ flask init-db
```

12. For each user you want to create, use `flask user create`.  
```
$ flask user create glitch
```  
This will print a random temporary password for that user to the screen, which they will have to change when they sign in. You cannot manually assign passwords from this prompt.  
You can also use the following commands here:  
- `flask user list`: List all users created
- `flask user delete`: Delete a user
- `flask user reset-password`: Reset a user's password

13. Exit the container. Simply type `exit` then press Enter.

14. It's now time to launch the containers. Run `docker-compose up` to start them up in the foreground. If there are any errors, they will be printed to the console.

15. If everything seems to be working, you can log into the dashboard with the users you created earlier by going to http://127.0.0.1:8000 in a browser.

16. Once you have confirmed everything is working, you can add `-d` to the end of the previous command to launch the containers in detached mode, and leave them running in the background.

If you are exposing the dashboard to multiple users on the internet, it is strongly recommended that you put it behind a reverse proxy like Nginx and set up a Let's Encrypt certificate to protect traffic to and from your web server with HTTPS. That is outside the scope of this guide, but a simple explanation on how to get started with that may come in the future.
