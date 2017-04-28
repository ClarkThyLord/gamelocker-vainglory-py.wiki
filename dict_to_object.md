# What is the dict_to_object function?
The dict_to_object function makes it easy and simple for you to convert a dictionary into an object.

## Usage:
The dict_to_object function requires one parameter.

**List of Parameters:**
* [dictionary](#dictionary)

## Parameters:
* ### dictionary

Dictionary to convert to a object.

## Examples
Getting samples data with args:
```python
   >>> import gamelocker
   >>> api = gamelocker.Vainglory(api_key)
   >>> dictionary = {"id"="123456789", "name"="ClarkthyLord"}
   >>> data = gamelocker.dict_to_object(dictionary)
```

## Uses
Tired of having to type ["key_name"] every time you want to retrieve data from a dictionary?<br>
Then the dict_to_object function is perfect for you! Turning that dictionary into an object can save you the trouble of typing the [""]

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
<b>dict_to_object is still in testing; use at your own risk!</b>