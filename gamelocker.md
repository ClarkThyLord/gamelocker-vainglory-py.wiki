# What is gamelocker?
A module composed of classes allowing easy and simple retrieval of data from Mad Glory's gamelocker.

## Uses
gamelocker is composed of multiple classes that make retrieving data from each title easy and simple.<br>
Import gamelocker:

```python
   >>> import gamelocker
```

### Classes
List of classes inside of gamelocker:
* [Vainglory](https://github.com/ClarkThyLord/madglory-ezl/wiki/gamelocker#vainglory)
* [DictObject](https://github.com/ClarkThyLord/madglory-ezl/wiki/gamelocker#dictobject)

## [Vainglory](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory)
Retrieving data from the Vainglory title is made easy and simple with our wrapper. Inside of gamelocker you'll find the Vainglory class which makes all this possible.<br>
The following is an example on how to retrieve data of a player with just three lines of code!
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> data = api.player(player_id)
```
Retrieving player data with an id is one of many functions in the Vainglory class pleases look [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory) for a more detailed view.

## [DictObject](https://github.com/ClarkThyLord/madglory-ezl/wiki/DictObject)
Turning dictionaries into objects!<br>
The following two are examples showing two different methods to turn dictionaries into objects:
1. By calling on the class directly
```python
   >>> import gamelocker
   >>> dictionary = {"id"="123456789", "name"="ClarkthyLord"}
   >>> object = gamelocker.DictObject(dictionary)
```
2. By calling on a function inside most gamelocker classes
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> dictionary = {"id"="123456789", "name"="ClarkthyLord"}
   >>> dict_object = api.dict_to_object(dictionary)
```
Converting dictionaries into objects can make work more efficient but can also lead to unwanted results! Please look [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/DictObject) for a more detailed view.