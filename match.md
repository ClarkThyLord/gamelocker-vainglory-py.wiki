# What is the match function?
The match function allows for easy and simple retrieval of a match in Vainglory with that match's id.

## Usage:
The match function requires one parameter and has two optional parameters.

**List of Parameters:**
* [match_id](#match_id)
* [region](#region)
* [toObject](#toobject)

## Parameters:
* ### match_id

The match's id. Reference: https://developer.vainglorygame.com/docs#get-a-single-match

* ### region

**Default:** *"na"*<br>
**Options:** *"na"*, *"eu"*, *"sg"*, *"ea"*, *"sa"*<br>
The match's region. Reference: https://developer.vainglorygame.com/docs#regions

* ### toObject

**Default:** *False*<br>
**Options:** *True*, *False*<br>
If data should be returned as an object.

## Examples
Getting match data with args:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> match_id = "dabda056-28a0-11e7-9456-063bc004098b" # Reference: https://developer.vainglorygame.com/docs#get-a-single-match
   >>> data = api.match(match_id)
```

Getting match data from a specific region:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> match_id = "dabda056-28a0-11e7-9456-063bc004098b" # Reference: https://developer.vainglorygame.com/docs#get-a-single-match
   >>> data = api.match(match_id, "eu")
```

Getting match data as an object:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> match_id = "dabda056-28a0-11e7-9456-063bc004098b" # Reference: https://developer.vainglorygame.com/docs#get-a-single-match
   >>> data = api.match(match_id, toObject=True)
```

### Example Code

You can find example code [here](https://github.com/ClarkThyLord/madglory-ezl/blob/master/code_examples/fetchMatch.py).

## Data Samples
How data is received & given:

### Before Wrapper
This is the JSON we get and process from gamelocker:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/match_before.json)

### After Wrapper
This is the dictionary you get from calling on match:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/data_examples/match_after.json)