# Minecraft Server setup

> Dockerized minecraft server

```bash
cp .env.example .env
```

Required to set `RCON_PASSWORD` in `.env` file

Make sure Docker Desktop has enough RAM available for the 8G container.
You can validate it with:

```bash
docker compose config
```

1. Watch start up (first launch may take a while)

```bash
docker logs minecraft-server -f
```

2. Install CurseForge application locally: <https://www.curseforge.com/download/app>

3. Select proper settings
  1. Select Minecraft
  2. Select Standard Modding folder
  3. Select Launch with CurseForge
  4. Link with Microsoft
  5. Sign in with Microsoft
  6. Under browse, search for <https://www.curseforge.com/minecraft/modpacks/all-the-mods-10>
  7. Click Install
  8. Click Play

4. Add a Minecraft multiplayer server
  1. In Minecraft launcher
  2. Select Multiplayer -> Add Server
  3. Enter any name; set Server Address to `localhost:2556`
    1. This is the server url if the minecraft server is running on the same PC
  4. Allow CurseForge to use local network if prompted
  5. Select Done, then join

5. For LAN players (on same network)
  1. Use the server PC’s local/private IP address (append at end ':2556')
    1. Typically looks like 192.168.1.x or 10.0.0.x
  2. Allow inbound TCP port 25565 through Windows Firewall

6. For remote players (on different network)
  1. Use the server PC's public IP address (append at end ':2556')
  2. Allow inbound TCP port 25565 through Windows Firewall
  3. Login into network router (typically accessible from http://192.168.0.1)
  4. Create a port-forward rule to connect port 25565 TCP to point at the server PC’s local/private IP address

View data in local `data/` directory

## Run Mincraft Server commands

```bash
docker exec -i minecraft-server rcon-cli list
docker exec -i minecraft-server rcon-cli "say Hello"
```
