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