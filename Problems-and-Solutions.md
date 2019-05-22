# Problems and Solutions

## Quick fix for AirMate with an empty page
### Date: 22.05.2019
From Rishat
1. Comment out minimax_watchdog part in docker-compose.yml
2. Edit `data_layer/.env. `
```
BIGCHAIN_URL = `http://<name_of_your_bigchain_db_container>:9984`
```
In my case:
```
BIGCHAIN_URL = `http://bigchaindb_bigchaindb_1:9984`
```
Then you should probably stop your AirMate related container and rebuild them

Note: it may take a few minutes before the project is built and you can see the map in localhost.

## Cannot start service db: Port 5432 is already allocated
### When: Starting airmate_db_1
### Date: 22.05.2019
From Evgenia

**Reason:** This error happens on bind for 0.0.0.0:5432. Port 5432 may be already used by PosgreSQL server (I have it installed so it seems to be the reason)

**Quick Solution:**
1. Go to bd section in docker-compose.yml
2. Change "ports" parameter from "5432:5432" to "5432"