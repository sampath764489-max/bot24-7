# Minecraft AFK Bot

This bot stays connected to `zenith7644.aternos.me:47171` as `noobda`, performs small AFK movements, and reconnects after disconnects.

Use an account you own for Microsoft authentication. The first run opens a Microsoft device-login prompt.

## Ubuntu VPS setup

```bash
sudo apt update
sudo apt install -y nodejs npm git
sudo mkdir -p /opt/minecraft-afk-bot
sudo cp -a . /opt/minecraft-afk-bot/
cd /opt/minecraft-afk-bot
sudo npm install
sudo cp .env.example .env
```

Run once in a terminal to authenticate:

```bash
cd /opt/minecraft-afk-bot
sudo -E node index.js
```

Follow the Microsoft sign-in URL shown in the terminal. Press `Ctrl+C` after the login is confirmed and the bot has spawned.

Enable it as a system service:

```bash
sudo useradd --system --home /opt/minecraft-afk-bot --shell /usr/sbin/nologin minecraft
sudo chown -R minecraft:minecraft /opt/minecraft-afk-bot
sudo cp minecraft-afk-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now minecraft-afk-bot
sudo systemctl status minecraft-afk-bot
```

View logs:

```bash
sudo journalctl -u minecraft-afk-bot -f
```
