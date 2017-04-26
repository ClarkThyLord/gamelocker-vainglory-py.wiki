# What is gamelocker?
A module composed of classes which allow easy and simple retrieval of data from Mad Glory's gamelocker.

## Uses
gamelocker is composed of classes which makes retrieving data from each title easy and simple
### Vainglory
Retrieving data from the Vainglory title is made easy and simple with our wrapper.<br>
The following is a example on how to retrieve data of a player with just three lines of code!
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> data = api.player(player_id)
```
Retrieving player data with an id is one of many functions in the Vainglory class pleases look [here](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory) for a more detailed look.
## Classes
List of classes inside of gamelocker:
* [Vainglory](https://github.com/ClarkThyLord/madglory-ezl/wiki/Vainglory)
* [DictObject](https://github.com/ClarkThyLord/madglory-ezl/wiki/DictObject)