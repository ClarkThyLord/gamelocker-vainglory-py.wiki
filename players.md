# What is the players function?
The players function allows for easy and simple retrieval of multiple players Vainglory history with their in-game name.

## Usage:
The players function requires one parameter and has two optional parameters.

**List of Parameters:**
* [args](#args)
* [region](#region)
* [toObject](#toobject)

## Parameters:
* ### args

Args to filter with. Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-players

* ### region

**Default:** *"na"*<br>
**Options:** *"na"*, *"eu"*, *"sg"*, *"ea"*, *"sa"*<br>
The players region. Reference: https://developer.vainglorygame.com/docs#regions

* ### toObject

**Default:** *False*<br>
**Options:** *True*, *False*<br>
If data should be returned as an object.

## Examples
Getting players history with args:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[playerNames]': 'ClarkthyLord,AmethystCrow,BryceHi'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-players
   >>> data = api.players(args)
```

Getting players history from a specific region:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[playerNames]': 'ClarkthyLord,AmethystCrow,BryceHi'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-players
   >>> data = api.players(args, "eu")
```

Getting players history as an object:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[playerNames]': 'ClarkthyLord,AmethystCrow,BryceHi'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-players
   >>> data = api.players(args, toObject=True)
```

### Example Code
You can find example code [here](https://github.com/ClarkThyLord/madglory-ezl/blob/master/code_examples/fetchPlayers.py).


## Data Samples
How data is received & given:

### Before Wrapper
This is the JSON we get and process from gamelocker:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/players_before.json)

### After Wrapper
This is the dictionary you get from calling on players:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/players_after.json)