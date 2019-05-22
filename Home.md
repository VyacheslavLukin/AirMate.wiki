# Vision

**AirMate - Green, Clean and Smart Future**

The first ever decentralized air quality platform where getting access to diverse high quality fastest growing data has never been this easy.

**Our Mission**

Starting with a focus and attention to the environment, AirMate will bring creative ideas with a solid platform linked with various eco friendly companies and individuals. Not only we took the advantage of blockchain innovation, but also attenuate the value of environment for improving the Earth.

Our goal is to provide hyperlocal open source air quality data and information by combining leading edge sensor technology, climate science and blockchain from the most trusted open source data not only locally but also internationally. Translating real-time data into environmental intelligence, AirMate transforms how we understand and manage our communities, cities, and industries to improve human and planetary health. We will set a new standard for computerized blockchain platform dependent on genuine esteem resources with nature and the Earth at the cutting edge.


# Actors

 - **citizen**: general user, wants to check what is the status of the air quality from time to time.
 - **data sharing volunteer**: one of the most important user, tech savvy, share sensor data, not only want to see the status also want to manage sensors, get revenue from the system of data sharing.
 - **business manager**: want to use air quality data in their companies, guarantee the trust. 
 - **government ecology service employee**: government use our system for preparing reports, government provide reports ecology manually, but using this platform they can use the shared data and minimize efforts.

# Technology and Framework
Comparison - [Vue.js vs Plotly Dash vs React](https://docs.google.com/document/d/1FVf5G68hp7ZIF5s7R_HsXwJTyoEuDDk5Hr8DJlm0mmQ/edit)

React

# Architecture
Write something here.

# Project Management

1. **Product Owner** - Vyacheslav Lukin
2. **Product/Project Manager** - Ezio Thapaliya
3. **Developers** 
- Frontend - Evgenia Kivotova, Rishat Rizvanov, Yaroslav Yudinskikh (Not Strictly)
- Backend - Dinar Salakhutdinov 


# Meeting Notes

- First Meeting - 17th May Physically at 16:00
- Second Meeting - 20 May Remote at 13:00
- Third Meeting - 21 May at 16:00

# Problems and Solutions

Quick fix for AirMate with an empty page.
1. Comment out minimax_watchdog part in docker-compose.yml
2. Edit data_layer/.env. 

BIGCHAIN_URL = `http://<name_of_your_bigchain_db_container>:9984`

The same name as in step 6
In my case 

BIGCHAIN_URL=http://bigchaindb_bigchaindb_1:9984

# User stories
| User story ID          | User story           | Issue link  |
| :--------------------: |--------------------| -----------:|
| AUS-1 | As a citizen I want to check current situation of air quality to understand quality of air in place where I currently situated.| Link |
| AUS-2 | As a citizen I want to have ability to filter data from stations and sensors based on sensor type so that I can get a quick view of the most interesting for me parameter. | Link |
| AUS-3 | As a citizen I want to see generalized air quality indicator (AQI) that shows situation in my place with single number.| Link |
| AUS-4| As a citizen I want to see patterns of air quality status over time in order to plan my activity. | Link |
| AUS-5 |As a [data sharing] volunteer I want to have a personal page where I can see my sensors and statistics on them. | Link |
| AUS-6 | As a volunteer I want to have ability to register in the system to get access to personal page. | Link |
| AUS-7 | As a volunteer I want to have ability to get information from the map about sensors data value according its GPS position to plan ahead where I will install new sensors. | Link |