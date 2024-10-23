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

## Configuration

* Replace the token in MainScript.py:
``` application = ApplicationBuilder().token('YOUR_BOT_TOKEN').build()```

## Environment Setup

It's recommended to use a virtual environment:
```
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage
Run the bot:
``` python MainScript.py ```


### Available Commands
> /start - Initiates the bot and shows main menu

The rest interactions are available through buttons only.

## Data Structure

### CSV Files Changes
> **Important**: The CSV files used in this project have been modified from their original versions. These modifications affect the data structure. I filled empty cells with 'none' string.

* battles.csv
> Contains battle information
>> Key columns: name, year, attacker_king, defender_king, etc.

* character-deaths.csv
> Contains character death information
>> Key columns: name, allegiances, gender, death_year, etc.

* character-predictions.csv
> Contains character information and predictions
>> Key columns: name, title, culture, house, etc.

## Function Reference
### MainScript.py Functions
``` start(update: Update, context: ContextTypes.DEFAULT_TYPE)```

Initializes the bot and displays the main menu.

* Parameters:

1. update: Telegram update object
2. context: Bot context
3. Returns: None


``` button(update: Update, context: ContextTypes.DEFAULT_TYPE) ```


Handles all button interactions in the bot.

* Parameters:

1. update: Telegram update object
2. context: Bot context
3. Returns: None

### PandaDatabaseFunctions.py Functions

``` get_csv_path(filename) ```

Returns the full path to a CSV file.

* Parameters:

1. filename: Name of the CSV file
2. Returns: String path

``` read_csv(filename) ```

Reads a CSV file into a pandas DataFrame.

* Parameters:

1. filename: Name of the CSV file
2. Returns: pandas DataFrame

``` get_battles_names(filename) ```

Retrieves all battle names from the battles CSV.

* Parameters:

1. filename: Name of the battles CSV file
2. Returns: List of battle names


``` get_characters_name(filename, word) ```

Retrieves character names starting with a specific letter.

* Parameters:

1. filename: Name of the characters CSV file
2. word: Starting letter
3. Returns: List of lists (paginated names)

