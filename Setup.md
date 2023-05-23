# Prerequisites

* Python>=3.10
* linux (for the botHandler)
  * `unzip` must be installed
* Pre-setup database
* Read and understand the [Terms Of Service](https://github.com/ServerScout-bust-cosmic-trespass/Discord-Bot/blob/main/TOS.md)
* Read and understand the [Privacy Policy](https://github.com/ServerScout-bust-cosmic-trespass/Discord-Bot/blob/main/PRIVACY.md)

# Automatic Setup

1. Download the file named `botHandler` [HERE](https://raw.githubusercontent.com/ServerScout-bust-cosmic-trespass/Discord-Bot/master/botHandler.pyw)
2. Make your file so that `botHandler.pyw` and `privVars.py` are in the same folder:
```
folderNameHere
│   botHandler.pyw
│   privVars.py
│
└───Discord-Bot
```
3. Edit or create a file called `privVars.py` so that it contains the following text:
```python
DISCORD_WEBHOOK = "https://discord.com/api/webhooks/..."
DISCORD_TOKEN = "..."
MONGO_URL = "mongodb+srv://Pilot1782:Hunter2@something.jsienoc.mongodb.net/?retryWrites=true&w=majority&authMechanism=DEFAULT"
```
3.5. Edit the variables to be those associated with the bot and db.
4. Run the file `botHandler.pyw` via `python3 botHandler.pyw`

# Manual Setup

1. Clone the repo or download the zip file
2. Install the reqs, via `pip install -r requirements.txt`
3. Create a file named `privVars.py` and create three variables
* `MONGO_URL`
* `DISCORD_WEBHOOK`
* `DISCORD_TOKEN`
4. Set the variables accordingly

# Running the bot

## Continuous

* Run the file `botHandler.py`

## Once

* Run the file `main.pyw`

# `privVars.py` Additional settings

* `DEBUG = False`
  * Whether to use debugging in the log, this will add a lot more to the log file and can be used if you have issues.
* `db_name = "MCSS"`
  * The name of the cluster
* `col_name = "scannedServers`
  * The name of the collection
* Twitch settings, these are not required but add more functionality to the bot
  * `client_id = ""`
  * `client_secret = ""`
* `IP_INFO_TOKEN = ""`
  * the token from `ipinfo.io` for location gathering