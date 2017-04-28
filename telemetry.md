# What is the telemetry function?
The telemetry function allows for easy and simple retrieval of a match's telemetry given the url.

## Usage:
The telemetry function requires one parameter.

**List of Parameters:**
* [url](#url)

## Parameters:
* ### url

Link to match's telemetry. Reference: https://developer.vainglorygame.com/docs#to-get-telemetry-data

**Where can you find a match's telemetry url?**<br>
We've organized our wrapper to place the telemetry url of a match in a dictionary.<br>
You can get a match's telemetry URL as follows:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> match_id = "dabda056-28a0-11e7-9456-063bc004098b" # Reference: https://developer.vainglorygame.com/docs#get-a-single-match
   >>> data = gamelocker.match(match_id)
   >>> data["telemetry"]["URL"]
```
Reference [here](https://github.com/ClarkThyLord/madglory-ezl/blob/master/examples/match_after.json) for a detailed view of what and where data is in a match.

## Examples
Getting telemetry data with url:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> url = "https://gl-prod-us-east-1.s3.amazonaws.com/assets/semc-vainglory/na/2017/04/24/03/56/0d49a1f0-28a2-11e7-8720-0242ac11000a-telemetry.json"
   >>> data = gamelocker.telemetry(url)
```

## Data Samples
How data is received & given:

### Before Wrapper
This is the JSON we get and process from gamelocker:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/examples/telemetry.json)

### After Wrapper
This is the dictionary you get from calling on telemetry:
[open](https://github.com/ClarkThyLord/madglory-ezl/blob/master/examples/telemetry.json)