# What is Vainglory?
Apart from being an actual game Vainglory is a class in the gamelocker module. This class allows easy and simple retrieval of data from Mad Glory's gamelocker.

## Uses
The Vainglory class contains everything and anything you'll need to retrieve data from gamelocker.

## List Of Functions:
List of functions inside Vainglory:

* [player](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#player)
* [players](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#players)
* [match](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#match)
* [matches](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#matches)
* [telemetry](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#telemetry)
* [samples](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#samples)
* [dict_to_object](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory#dict_to_object)

## Main Functions
The Vainglory class makes it easy and simple to retrieve the following data from Mad Glory's gamelocker.

### [player](https://github.com/ClarkThyLord/madglory-ezl/wiki/player)
The player function allows for easy and simple retrieval of a player's Vainglory history.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> player_id = "99b050b8-cd6b-11e5-b233-06eb725f8a76"  # Reference: https://developer.vainglorygame.com/docs#get-a-single-player
   >>> data = gamelocker.player(player_id)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/player).

### [players](https://github.com/ClarkThyLord/madglory-ezl/wiki/players)
The players function allows for easy and simple retrieval of multiple players Vainglory history.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[playerNames]': 'ClarkthyLord,AmethystCrow,BryceHi'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-players
   >>> data = gamelocker.players(args)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/players).


### [match](https://github.com/ClarkThyLord/madglory-ezl/wiki/match)
The match function allows easy and simple retrieval of a Vainglory match.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> match_id = "dabda056-28a0-11e7-9456-063bc004098b" # Reference: https://developer.vainglorygame.com/docs#get-a-single-match
   >>> data = gamelocker.match(match_id)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/match).


### [matches](https://github.com/ClarkThyLord/madglory-ezl/wiki/matches)
The matches function allows for easy and simple retrieval of multiple Vainglory matches.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {'filter[createdAt-start]': '2017-01-22T00:00:00Z', 'page[limit]': '50', 'filter[playerNames]': 'ClarkthyLord', 'sort': '-createdAt'} # Reference: https://developer.vainglorygame.com/docs#get-a-collection-of-matches
   >>> data = gamelocker.matches(args)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/matches).


### [telemetry](https://github.com/ClarkThyLord/madglory-ezl/wiki/telemetry)
The telemetry function allows for easy and simple retrieval of a matches telemetry data.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> link = "https://gl-prod-us-east-1.s3.amazonaws.com/assets/semc-vainglory/na/2017/04/24/03/56/0d49a1f0-28a2-11e7-8720-0242ac11000a-telemetry.json"
   >>> data = gamelocker.telemetry(link)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/telemetry).


### [samples](https://github.com/ClarkThyLord/madglory-ezl/wiki/samples)
The samples function allows for easy and simple retrieval of random Vainglory matches.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> args = {"page[limit]": 50, "sort": "-createdAt"}  # Reference: https://developer.vainglorygame.com/docs#samples
   >>> data = gamelocker.samples(args)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/samples).


## Extra Functions
### [dict_to_object](https://github.com/ClarkThyLord/madglory-ezl/wiki/dict_to_object)
The dict_to_object function allows for dictionaries to be easily converted to objects.<br>
Example of usage:

```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> dictionary = {"id"="123456789", "name"="ClarkthyLord"}
   >>> data = gamelocker.dict_to_object(dictionary)
```

For a more detailed view please visit [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/dict_to_object).