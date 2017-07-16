# What is the matches function?
The matches function allows for easy and simple retrieval of a matches in Vainglory with args to filter.

## Usage:
The matches function requires one parameter and has two optional parameters.

**List of Parameters:**
* [args](#args)
* [region](#region)
* [toObject](#toobject)

## Parameters:
* ### args

Args to filter with. Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-matches

* ### region

**Default:** *"na"*<br>
**Options:** *"na"*, *"eu"*, *"sg"*, *"ea"*, *"sa"*<br>
Region of the matches. Reference: https://developer.vainglorygame.com/docs#regions

* ### toObject

**Default:** *False*<br>
**Options:** *True*, *False*<br>
If data should be returned as an object.

## Examples
Getting matches data with args:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[createdAt-start]': '2017-01-22T00:00:00Z', 'page[limit]': '50', 'filter[playerNames]': 'ClarkthyLord', 'sort': '-createdAt'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-matches
   >>> data = api.matches(args)
```

Getting matches data from a specific region:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[createdAt-start]': '2017-01-22T00:00:00Z', 'page[limit]': '50', 'filter[playerNames]': 'ClarkthyLord', 'sort': '-createdAt'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-matches
   >>> data = api.matches(args, "eu")
```

Getting matches data as an object:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[createdAt-start]': '2017-01-22T00:00:00Z', 'page[limit]': '50', 'filter[playerNames]': 'ClarkthyLord', 'sort': '-createdAt'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-matches
   >>> data = api.matches(args, toObject=True)
```

### Code Examples
You can find example code [here](https://github.com/ClarkThyLord/madglory-ezl/blob/master/code_examples/fetchPlayers.py).

## Data Samples
How data is received & given:

### Before Wrapper
This is the JSON we get and process from gamelocker:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/matches_before.json)

### After Wrapper
This is the dictionary you get from calling on matches:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/matches_after.json)