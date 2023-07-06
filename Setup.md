# Prerequisites

* Python>=3.10
* linux (for the botHandler)
  * `unzip` must be installed
* Pre-setup database
* Read and understand the [Terms Of Service](https://github.com/MCServerScout/Discord-Bot/blob/master/TOS.md)
* Read and understand the [Privacy Policy](https://github.com/MCServerScout/Discord-Bot/blob/master/PRIVACY.md)

# Automatic Setup

1. Download the file named `botHandler` [HERE](https://raw.githubusercontent.com/MCServerScout/Discord-Bot/master/botHandler.pyw)
2. Make your file so that `botHandler.pyw` and `privVars.py` are in the same folder:
```
folderNameHere
│   botHandler.pyw
│   privVars.py
│
└───Discord-Bot
```
3. Create and edit a file named ```privVars.py``` and paste the following text:
```python
# any variable with a default value is optional, while those with '...' are required
DISCORD_TOKEN = "..."
DISCORD_WEBHOOK = "..."
MONGO_URL = "..."
# db_name = "MCSS"  # optional
# col_name = "scannedServers"  # optional
client_id = "..."  # twitch client id
client_secret = "..."  # twitch client secret
# DEBUG = False  # optional
IP_INFO_TOKEN = "..."  # ipinfo.io token

# scanner settings
max_threads = 10
max_pps = 1000
```
4. Edit the variables such that they contain the correct information.

5. Run the file `botHandler.pyw` via `python3 botHandler.pyw`

# Manual Setup

1. Clone the repo or download the zip file
2. Run the script 'setup.py' with the following command:

```shell
python3 setup.py
```

## Note:

The command for python might be under a different name, here are the most common names if `python3` doesn't work:
- `python`
- `py`
- `py3`

4. Open the file `setup.py` and edit the variables that have `...` as their value to the correct values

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
  * The token from `ipinfo.io` for location gathering
* `max_threads  = 10`
  * Determines the maximum number of threads the scanner can use
* `max_pps = 1000`
  * Determines the maximum number of pings the scanner can send
* `cstats = ""`
  * Adds a custom field to the stats message