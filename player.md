# What is the player function?
The player function allows for easy and simple retrieval of a player's Vainglory history with their id.

## Usage:
The player function requires one parameter and has two optional parameters.

**List of Parameters:**
* [player_id](#player_id)
* [region](#region)
* [toObject](#toobject)

### Parameters:
* ### player_id

The player's id. Reference: https://developer.vainglorygame.com/docs#get-a-single-player

* ### region

**Default:** *"na"*<br>
**Options:** *"na"*, *"eu"*, *"sg"*, *"ea"*, *"sa"*<br>
The player's region. Reference: https://developer.vainglorygame.com/docs#regions

* ### toObject

**Default:** *False*<br>
**Options:** *True*, *False*<br>
If data should be returned as an object.

## Examples:
Getting player's history with player_id:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> player_id = "99b050b8-cd6b-11e5-b233-06eb725f8a76"  # Reference: https://developer.vainglorygame.com/docs#get-a-single-player
   >>> data = api.player(player_id)
```

Getting player's history from a specific region:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> player_id = "99b050b8-cd6b-11e5-b233-06eb725f8a76"  # Reference: https://developer.vainglorygame.com/docs#get-a-single-player
   >>> data = api.player(player_id, "eu")
```

Getting player's history as an object:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> player_id = "99b050b8-cd6b-11e5-b233-06eb725f8a76"  # Reference: https://developer.vainglorygame.com/docs#get-a-single-player
   >>> data = api.player(player_id, toObject=True)
```
### Example Code
You can find example code [here](https://github.com/ClarkThyLord/madglory-ezl/blob/master/code_examples/fetchPlayer.py).

## Data Samples
How data is received & given:

### Before Wrapper
This is the JSON we get and process from gamelocker:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/player_before.json)

### After Wrapper
This is the dictionary you get from calling on player:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/player_after.json)