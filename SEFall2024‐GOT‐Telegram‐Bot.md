## Introduction
This is a simple telegram bot that provides information about Game of Thrones battles, characters, and deaths using CSV data files. You can find the original csv files [HERE](https://www.kaggle.com/datasets/mylesoneill/game-of-thrones).

# Table of Contents
* [Installation](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit##installation)
* [Configuration](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit#configuration)
* [Usage](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit#usage)
* [Data Structure](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit#data-structure)
* [Function Reference](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit#function-reference)
* [Examples](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit#examples)
* [Troubleshooting](https://github.com/LRCdevamp/SEFall2024-GOT-Telegram-Bot/wiki/Home/_edit#troubleshooting)

## Installation
### Prerequisites
* Python 3.x
* Dependencies (from requirements.txt):
```
Copyanyio==4.6.0
certifi==2024.8.30
h11==0.14.0
httpcore==1.0.6
httpx==0.27.2
idna==3.10
numpy==2.1.1
pandas==2.2.3
python-dateutil==2.9.0.post0
python-telegram-bot==21.6
pytz==2024.2
six==1.16.0
sniffio==1.3.1
tzdata==2024.2
```
## Setup
1. Clone the repository
2. Install dependencies using pip:
> ``` pip install -r requirements.txt ```
3. Place CSV files in the same directory as the scripts:
> * battles.csv
> * character-deaths.csv
> * character-predictions.csv
4. Configure your Telegram bot token in MainScript.py
