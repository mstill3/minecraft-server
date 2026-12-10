# Minecraft Server

> Dockerized Minecraft Server

## Notes

- View data in local `data/` directory

## Pre-requisites

- Install & run Docker

## Setup

> First time only

1. Create a local `.env` file from template:

  ```bash
  cp .env.example .env
  ```

1. Set the remaining `.env` values as desired
   1. Required to set `RCON_PASSWORD` in `.env` file

## Running

### Start up via compose

```bash
compose up -d
```

### Watch start up

First launch may take a while

  ```bash
  docker logs minecraft-server -f
  ```

### Shut down via compose

```bash
compose down
```

## Commands

```bash
docker exec -i minecraft-server rcon-cli list
docker exec -i minecraft-server rcon-cli "say Hello"
```

---

1. Install CurseForge application locally: <https://www.curseforge.com/download/app>

2. Select proper settings
  1. Select Minecraft
  2. Select Standard Modding folder
  3. Select Launch with CurseForge
  4. Link with Microsoft
  5. Sign in with Microsoft
  6. Under browse, search for <https://www.curseforge.com/minecraft/modpacks/all-the-mods-10>
  7. Click Install
  8. Click Play

3. Add a Minecraft multiplayer server
  1. In Minecraft launcher
  2. Select Multiplayer -> Add Server
  3. Enter any name; set Server Address to `localhost:25565`
    1. This is the server url if the minecraft server is running on the same PC
  4. Allow CurseForge to use local network if prompted
  5. Select Done, then join

4. For LAN players (on same network)
  1. Use the server PC’s local/private IP address (append at end ':25565')
    1. Typically looks like 192.168.1.x or 10.0.0.x
  2. Allow inbound TCP port 25565 through Windows Firewall

5. For remote players (on different network)
  1. Use the server PC's public IP address (append at end ':25565')
  2. Allow inbound TCP port 25565 through Windows Firewall
  3. Login into network router (typically accessible from http://192.168.0.1)
  4. Create a port-forward rule to connect port 25565 TCP to point at the server PC’s local/private IP address
