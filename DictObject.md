# What is DictObject?
DictObject is a class within gamelocker which converts a python dictionary into a object.

## How It Works
### To Call DictObject Directly:
```python
   >>> gamelocker.DictObject(dictionary)
```

### To Convert A Dictionary To A Object From Within Another gamelocker Class:
```python
   >>> api = gamelocker.Vainglory(vg_api_key) # Create the instance of the class
   >>> dictionary = {"id"="123456789", "name"="ClarkthyLord"}
   >>> data = api.dict_to_object(dictionary) # Convert a dictionary to a object
```

## Example:
The dict_to_object class would turn the following dictionary into an object:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> dictionary = {"id": "123456789", "name": "ClarkthyLord", "region": "na", "titles": ["developer", "creator"], "extra": {"likes": "vainglory", "dislikes": "pain"}}
   >>> data = api.dict_to_object(dictionary)
```

## Uses
Tired of having to type ["key_name"] every time you want to retrieve data from a dictionary?<br>Then the DictObject class is perfect for you! Turning that dictionary into an object can save you the trouble of typing the [""]

### Retrieving A Simple Value
* Before
```python
   >>> data["name"]
```
* After
```python
   >>> data.name
```

### Retrieving A Value From A List
* Before
```python
   >>> data["titles"][1]
```

* After
```python
   >>> data.titles[1]
```

### Retrieving A Value From A Dictionary
* Before
```python
   >>> data["extra"]["likes"]
```

* After
```python
   >>> data.extra["likes"]
```

## Notice
<b>DictObject is still in testing; use at your own risk!</b>