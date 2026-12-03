# Self-hosted Minecraft Java server

Minecraft runs in Docker Compose on an Ubuntu VM hosted by a Windows ThinkCentre. Local players connect over the home network. Remote friends connect through Tailscale.

## Connect to the server

| Where you are | Address | How to find it |
| --- | --- | --- |
| Home network | `<UBUNTU_LAN_IP>:25565` | Run `ip -br -4 addr` inside Ubuntu. Use the address on `ens33` or the VM's LAN interface and omit the slash and prefix length. |
| Outside the home network | `<UBUNTU_TAILSCALE_IP>:25565` | Run `tailscale ip -4` inside Ubuntu. |

In Minecraft Java Edition, open **Multiplayer → Add Server** and enter the address. Use the version shown in the server startup log. This setup originally started on Java Edition **26.3**. Windows, macOS, and Linux players can join using the matching Java client.

Keep actual IPs, share links, account details, and credentials in private notes. Send each friend their invite and the Tailscale address privately.

## Give friends remote access

1. In the Tailscale admin console, open **Access controls → JSON editor**. Grant `autogroup:shared` access to the Ubuntu VM's Tailscale IP on `tcp:25565` only. Replace any default allow-all grant that applies to shared users. Keep the rules for your own devices and SSH.
2. Open **Machines**, find the Ubuntu VM, and select **⋯ → Share**. Send each friend a device-share invite.
3. Each friend installs Tailscale on their gaming computer, signs in with their own account, accepts the invite, and leaves Tailscale connected while playing.

Example guest grant. Replace the placeholder in your private policy.

```json
{
  "src": ["autogroup:shared"],
  "dst": ["<UBUNTU_TAILSCALE_IP>"],
  "ip": ["tcp:25565"]
}
```

[Tailscale machine sharing documentation](https://tailscale.com/docs/features/sharing)

## Admin commands

SSH into Ubuntu and run these from `~/minecraft`.

| Task | Command |
| --- | --- |
| Validate the Compose file | `sudo docker compose config --quiet` |
| Start or apply Compose changes | `sudo docker compose up -d` |
| Check container status | `sudo docker compose ps` |
| Watch joins, departures, and warnings | `sudo docker compose logs --tail=50 -f minecraft` |
| List players online | `sudo docker compose exec minecraft rcon-cli list` |
| Watch CPU and RAM usage | `sudo docker stats $(sudo docker compose ps -q minecraft)` |
| Restart Minecraft | `sudo docker compose restart minecraft` |
| Stop Minecraft cleanly | `sudo docker compose stop minecraft` |

Press **Ctrl+C** to exit live logs or stats. Minecraft keeps running. Look for `Done` in the startup log before joining. The idle pause while the world is empty is normal. The player list uses RCON inside the container. Publish only the Minecraft game port, TCP `25565`.

To limit who can enter the world, add `WHITELIST: "YourJavaName,FriendJavaName"` under `environment` in `compose.yaml`, then run `sudo docker compose up -d`. Include your own Java username.

## Keep the server running and save the world

- Set Windows sleep and hibernate to **Never** while plugged in. The screen can turn off. Keep the Ubuntu VM running in VMware.
- Set `restart: unless-stopped` on the Minecraft service so Docker can bring it back when Docker starts. The VM itself still needs to boot after a host restart.
- The Compose mount `./data:/data` keeps the world, player inventories, and settings in `~/minecraft/data`. For a backup, stop Minecraft, copy that folder somewhere outside the VM, then start the service again.
