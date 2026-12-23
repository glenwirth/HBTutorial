# HBTutorial

A Docker Compose stack that runs [HighByte](https://www.highbyte.com/) Intelligence Hub with its configuration pulled from Git.

The configuration is based on the [Case Study](https://support.highbyte.com/kb/getting-started#case-study) in the HighByte Knowledge Base.

## Quick start

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/), or Docker Engine with the Compose plugin on Linux, and start it.
2. Get this repo, either way:
   - **Without Git:** download the [ZIP file](https://github.com/glenwirth/HBTutorial/archive/refs/heads/main.zip) and extract it.
   - **With [Git](https://git-scm.com/downloads) installed:** run `git clone https://github.com/glenwirth/HBTutorial.git`.
3. Open a terminal in the folder that contains `compose.yaml`, and start the containers:

   ```sh
   docker compose up -d
   ```

The hub needs internet access to pull its configuration. Its configuration UI is at http://localhost:45245.

The stack sets `ACCEPT_EULA=Y`, which accepts the [HighByte EULA](https://www.highbyte.com/hubfs/highbyte_intelligence_hub_eula.pdf).

## How it works

| Service | What it does |
|---|---|
| `highbyte-files` | Copies the settings file, certificate store and `files` folder into the `appdata` volume, replacing the versions there, then exits. |
| `highbyte` | Starts after the copy, with the same volume mounted at `/usr/local/highbyte/appData`. Loads the deployment file on every start. |

These must be beside `compose.yaml`.

> **For demos only.** The certificate store in this repository is public, so don't use it on a hub that holds real passwords or certificates.

| File | What it is |
|---|---|
| `deployment-settings.json` | Points the hub at its configuration in Git |
| `intelligencehub-certificatestore.pkcs12` | The hub's certificate store. It can hold private keys. |
| `files` | Folder of files for the hub's pipelines, copied with its subfolders to `/usr/local/highbyte/appData/files`. The hub can read and write the copies. In a File connection, use `../appData/files`. |

`deployment-settings.json` is a small pointer file. Its `repos` list names the Git repositories, and its `fragments` list names the deployment files and branches to load from them. It loads one deployment, [`intelligencehub-deployment_HB_Tutorial_Start.json`](intelligencehub-deployment_HB_Tutorial_Start.json), from the `main` branch of this repository on GitHub.

This repository is public, so the hub needs no Git login to read it.

## Loading the completed tutorial

The stack starts with the tutorial's starting point. To see the finished version, load [`intelligencehub-deployment_HB_Tutorial_Completed.json`](intelligencehub-deployment_HB_Tutorial_Completed.json) in either of these ways:

- **When the hub starts:** in `deployment-settings.json`, change `deployFile` to `intelligencehub-deployment_HB_Tutorial_Completed.json`. Then run `docker compose up -d --force-recreate`.
- **While the hub is running:** import the file with the hub's Project Import feature. This lasts until the hub restarts, when it loads the deployment named in `deployment-settings.json` again.

Both ways can replace your own work in the hub, so export anything you want to keep first.

## Changing the configuration

To change what the hub loads, edit `fragments` in `deployment-settings.json`. Each `repoName` must match the `name` of an entry in `repos`.

Then recreate the containers to copy the file and restart the hub:

```sh
docker compose up -d --force-recreate
```

The deployment replaces the hub's configuration on each start, so make lasting changes in Git, not in the hub's UI. The hub reads the deployment from GitHub, so push your changes before you restart it.

## Settings

To change any of these, copy `.env.example` to `.env` and edit the values there:

| Variable | Default | What it controls |
|---|---|---|
| `HIGHBYTE_IMAGE` | `highbyte/intelligence-hub:latest` | Hub image. Use a version at least as new as the one that exported the deployment. Docker keeps using the `latest` it already has, so run `docker compose pull` to get a newer one. |
| `HIGHBYTE_CONFIG_PORT` | `45245` | Configuration UI port |
| `HIGHBYTE_MQTT_PORT` | `1885` | MQTT broker port |
| `HIGHBYTE_DATA_PORT` | `8885` | REST data and i3X port |
| `HIGHBYTE_DEPLOYMENT_FILE_NAME` | `deployment-settings.json` | File beside `compose.yaml` that the hub loads |

## Stopping

`docker compose down` stops the stack and keeps the volume. `docker compose down -v` also deletes the volume and all the hub's data in it.
