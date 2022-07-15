## Architecture

Before setting up **NeosVR-Headless-WebUI**, it is important to understand the architecture that exists between the web interface and headless clients. There are two main components: The _manager server_ and one or several _RPC servers_. The diagram below shows how these play into the whole setup.

![A diagram showing a distributed setup of one web server and two servers running two headless clients each.](diagram.png)

The web server communicates directly with the **manager server** only. It consolidates and manages the RPC servers and polls them for their status of running sessions, connected users, etc. at a regular interval. Commands received by the manager server are forwarded to the appropriate RPC server running the headless client the command is intended for.

The **RPC servers** run on each physical host that is running headless clients, and is responsible for allowing the remote control of one or more headless clients on that host. 

Other things to note about each one of these servers:

- **Manager Server**
  - This ships with this project because it is directly tied to the web server.
  - There should only ever be one running, and it should run on the same machine as the web server.
  - This separation allows the web server to be restarted independently without losing information about running headless clients.
- **RPC Servers**
  - This ships with [NeosVR-Headless-API](https://github.com/glitchfur/NeosVR-Headless-API) which needs to be set up on each machine you intend to run headless clients on. Refer to that project's [Getting started](https://github.com/glitchfur/NeosVR-Headless-API/wiki/Getting-started) page for information on how to set that up.
  - Exactly one of these should be running per physical host. There is no limit to how many headless clients can be launched with each one, but it's a good idea to keep it reasonable.

This architecture exists because **NeosVR-Headless-WebUI** was built from the ground up to handle running large scale events in Neos, with headless clients distributed across many physically separate hosts. Of course, if you are only hosting one headless client, your situation will be much simpler. You'll only need one RPC server and one manager server, but both are still required.

## Installation

Setting up **NeosVR-Headless-WebUI** with Docker is the quickest and easiest way to get up and running. At the moment, it is the only documented and supported method of running the dashboard. Manual installation instructions will come at a later date. If you're feeling adventurous, you can check out the [Flask documentation](https://flask.palletsprojects.com) and the [Dockerfile](https://github.com/glitchfur/NeosVR-Headless-WebUI/blob/master/Dockerfile) for hints.

It is assumed that you already have a working headless client configuration and have experience using it. If you don't, these resources will help point you in the right direction:

- [Neos Wiki page for the headless client](https://wiki.neos.com/Headless_Client)
- [SteamCMD setup instructions](https://developer.valvesoftware.com/wiki/SteamCMD)
- [Mono repositories for different distributions](https://www.mono-project.com/download/stable/)
- Alternatively, you can use **shadowpanther**'s [headless client container](https://hub.docker.com/r/shadowpanther/neosvr-headless)

You will also need [Docker](https://docs.docker.com/engine/install/) itself to run the dashboard. Once you have a working headless client setup, you can proceed with [[Running the dashboard with Docker]].
