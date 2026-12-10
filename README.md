# Minecraft Server

> Dockerized Minecraft Server

## Notes

- [docker-minecraft-server docs](https://docker-minecraft-server.readthedocs.io/en/latest)
- On Windows OS, I would highly recommend installing [git bash](https://git-scm.com/install/windows) and using that terminal to run these commands
- Server files are stored in local `data/` directory
- If `.env` `PORT` differs from 25565, use that port in firewall, router, and player instructions
- Firewall and router steps are only needed for other players to connect
- Router forwarding should target the server PC’s **private** IP and the published host port

## Pre-requisites

- Install & run [Docker](https://www.docker.com/products/docker-desktop)

## Setup

> First time only

1. Clone this repository locally:

    ```bash
    git clone https://github.com/mstill3/minecraft-server.git
    ```

1. Inside a terminal, traverse to this repository directory on your local computer

    ```bash
    cd minecraft-server/
    ```

1. Copy the `.env.example` file into a new `.env` file:

    ```bash
    cp .env.example .env
    ```

1. Set the remaining `.env` values as desired
    1. Required to set `RCON_PASSWORD` in `.env` file to whatever you want

1. Allow port through firewall
    1. Allow inbound TCP traffic on port `25565` through the PC’s firewall

1. Port forward on router **(for remote players to access)**
    1. Forward TCP port `25565` on the router to the server PC’s **private** IP and port `25565`

## Running Server

### Start up via compose

```bash
docker compose up -d
```

### Watch start up

> First launch may take a while

```bash
docker logs minecraft-server -f
```

## Connect to Server

1. Install [CurseForge application](https://www.curseforge.com/download/app) on local computer

1. Within CurseForge, Select Minecraft, Standard Modding folder, Sign in with Microsoft

1. Within CurseForge, Under Browse, search for [All the Mods 10](https://www.curseforge.com/minecraft/minecraft-mods/all-the-mods-10), install it, and launch

1. Within Minecraft, choose **Multiplayer -> Add Server**
    1. If Minecraft is being run on same PC as server, enter `localhost:25565`

1. LAN players (on same network)
    1. Use the server PC’s **private** IP with port (for example, `192.168.1.20:25565`)

1. Remote players (on different network)
    1. Use the server PC’s **public** IP with port

## Stopping Server

### Shut down via compose

```bash
docker compose down
```

## Server Commands

```bash
docker exec -i minecraft-server rcon-cli list
docker exec -i minecraft-server rcon-cli "say Hello"
docker exec -i minecraft-server rcon-cli help
```
