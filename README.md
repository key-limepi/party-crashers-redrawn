![Party Crashers Redrawn Logo | 500](https://github.com/key-limepi/party-crashers-redrawn/blob/main/public/Assets/Images/logo.png?raw=true)
**Party Crashers Redrawn** is a 2D ASYM (Similiar to the likes of *Dead By Daylight* and *Outcome Memories*) made for [Formbar](https://github.com/csmith1188/Formbar.js) programmed in Javascript and Python. This **README** acts as a guide for installing, running, and managing the game, as well as documents for future updates to come.
> [!CAUTION]
> This game is in early development, expect bugs and changes to the game as things advance in the future.
## Requirements (Before you host)
If you are **hosting the game**, you will need a few things before you do so. These things include:
- [Python 3](https://www.python.org/downloads/)
- An open port on your router/server (port `8000` is the default, but can be changed in `.env`)
- Around 3GB of RAM (at the *least*, 4GB works perfectly on my server)
- A stable internet connection (Over ~100 ping things start to get pretty choppy...)
# Hosting
now that you have everything you need, lets get started! its very simple, really.
> [!TIP]
 >This works best on Linux/macOS, since other operating systems cannot pull from the github automatically. It still works, however.
## Windows
On Windows, there is a file named `start-server.bat` which is a one-click way to begin the server. By default, it runs on port `8000`.
> [!WARNING]
> This batch script **will not** update the game automatically. We are working on fixing this, but as of now it does not work!

## macOS/Linux
On macOS and Linux, you can run `start-server.sh` to start the game server on port `8000`.
> You may need to use `chmod +x start-server.sh` so the command can run first.
## Manually
If you'd rather not use the scripts, you can start everything yourself. The server only uses Python's standard library, so there's nothing to `pip install`!
1. Clone the repo and step into it:
   ```bash
   git clone https://github.com/key-limepi/party-crashers-redrawn.git
   cd party-crashers-redrawn
   ```
2. Copy `.env-template` to `.env` and fill it in (see [Configuration](#configuration) below).
3. Start the server:
   ```bash
   python3 server.py
   ```
   To use a different port without editing `.env`, pass it as an argument: `python3 server.py 8080`
4. Open `http://localhost:8000` (or your server's address and port) in a browser, and you're in!

> [!NOTE]
> Running `server.py` directly **skips auto-updating**. If you want daily updates, run `python3 autoupdate.py` instead. That's what the start scripts do.

# Configuration
All settings live in a `.env` file in the root of the repo. Copy `.env-template` to `.env` to get started. If you set the same variable in your real environment, it takes priority over `.env`.

| Setting | Default | What it does |
| --- | --- | --- |
| `PORT` | `8000` | The port the server runs on |
| `FORMBAR_MODE` | `true` | `true` = online with Formbar logins and digipogs, `false` = local testing (free, no Formbar needed) |
| `FORMBAR_ADDRESS` | *(empty)* | The address of the Formbar server to log in through |
| `FORMBAR_CLIENT_URL` | `FORMBAR_ADDRESS` | The Formbar address players' browsers get sent to (only needed if it's different) |
| `URL` | *(empty)* | The public address of *your* game server, used for the Formbar login redirect |
| `POOL_ID` | `74` | The digipog pool that payments get sent to |
| `ROUND_COST` | `15` | Digipogs it costs to play a round (`0` = free) |
| `MALICE_PER_ROUND` | `1` | Malice earned per round played |
| `MALICE_PRICE` | `10` | Digipogs per malice purchase |
| `MALICE_PER_BUY` | `1` | Malice gained per purchase |
| `AUTO_UPDATE` | `true` | Set to `false` to turn off auto-updating |
| `UPDATE_TIME` | `02:00` | When to pull updates and restart each day (24 hour time) |
| `UPDATE_TZ` | `America/New_York` | Timezone for `UPDATE_TIME` |

> [!TIP]
> Just want to mess around by yourself or with friends on your network? Set `FORMBAR_MODE=false`. Rounds are free and you don't need a Formbar server at all.

# Admins
Admins (mods) get access to the in-game mod menu, which can do things like force start or end rounds, set health or time, give malice, clear traps, and unlock dev characters.
1. Join the game and click **show my id** to see your Formbar ID.
2. Paste the ID into `admins.txt`, one per line. Lines starting with `#` are ignored.
3. Save the file and rejoin. No restart needed!

> [!NOTE]
> When `FORMBAR_MODE=false`, `admins.txt` isn't used. Anyone whose name starts with `cakes` is an admin instead.

# Updating
- **macOS/Linux:** `start-server.sh` pulls the newest code when it starts, then pulls and restarts the server every day at `UPDATE_TIME`. Local changes (like your `admins.txt`) are kept.
- **Windows / manual:** run `git pull` yourself whenever you want the newest version, then restart the server.

You can see what changed in each update in [`public/changelog.md`](public/changelog.md).

# Playing
Once the server is up, everyone just opens the server's address in their browser. Each round, one player is picked as the **killer** and everyone else plays as a **survivor**. Survivors try to stay alive until the timer runs out, and the killer tries to take them all out first. When only one survivor is left, **Last Man Standing** kicks in!

## Controls
| Key | Action |
| --- | --- |
| `←` / `→` | Move |
| `↑` / `Space` | Jump |
| `↓` | Down |
| `Z` `X` `C` `V` `B` `N` | Abilities 1 to 6 (depends on your character) |

All keys can be rebound in the settings menu. Each character's abilities are shown on the character select screen.

## Characters
| Survivors | Killers |
| --- | --- |
| Lux, Toko, Sonic, Tails, Mario, Noelle | Evil Lux, Shadow Mario |

Some extra characters (like Super Sonic, Nyan Cyat and Bear5) are dev-only and can be unlocked by admins.

# Troubleshooting
- **Can't connect from another device:** make sure the port (`8000` by default) is open in your firewall/router, and that you're using the server's IP address, not `localhost`.
- **`[UPDATE] no tz database` message:** this is common on Windows. It falls back to UTC-5, but `pip install tzdata` fixes it.
- **`python3` isn't found on Windows:** use `python` instead, or reinstall Python with *Add to PATH* checked.
- **Lag or choppy movement:** players with over ~100 ping will have a rough time. Hosting closer to your players helps.

# License
Party Crashers Redrawn is licensed under the [GNU GPL v3](LICENSE).
