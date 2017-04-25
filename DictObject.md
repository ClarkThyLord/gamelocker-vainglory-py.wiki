# What is DictObject?
DictObject is a class within gamelocker which converts a python dictionary into a object.

### Example:
The DictObject class would turn the following dictionary into an object:
> {"id": "123456789", "name": "ClarkthyLord", "region": "na", "titles": ["developer", "creator"], "extra": {"likes": "vainglory", "dislikes": "pain"}}

### Uses
Tired of having to type ["key_name"] every time you want to retrieve data from a dictionary?<br>Then the DictObject class is perfect for you! Turning that dictionary into an object can save you the trouble of typing the [""]

   ### Retrieving a simple value
   * Before
      > data["name"]

   * After
      > data.name

   ### Retrieving a value from a list
   * Before
      > data["titles"][1]

   * After
      > data.titles[1]

   ### Retrieving a value from a dict
   * Before
      > data["extra"]["likes"]

   * After
      > data.extra["likes"]

### Notice
<b>DictObject is still in testing; use at your own risk!</b>