## Dictionary

`car = {`
  `"brand": "Ford",`
  `"model": "Mustang",`
  `"year": 1964`
`}`

1. **clear()**	Removes all the elements from the dictionary
2. **copy()**	Returns a copy of the dictionary
3. **fromkeys()**	Returns a dictionary with the specified keys and value
4. **get()**	Returns the value of the specified key

`x = car.get("model")` `### Mustang`

5. **items()**	Returns a list containing a tuple for each key value pair

`x = car.items()` `### dict_items([('brand', 'Ford'), ('model', 'Mustang'), ('year', 1964)])`

6. **keys()**	Returns a list containing the dictionary's keys

`x = car.keys()` `### dict_keys(['brand', 'model', 'year'])`

7. **pop()**	Removes the element with the specified key

`car.pop("model")` `### {'brand': 'Ford', 'year': 1964}`

8. **popitem()**	Removes the last inserted key-value pair

`removes the item that was last inserted into the dictionary`

9. **setdefault()**	Returns the value of the specified key. If the key does not exist: insert the key, with the specified value

`x = car.setdefault("model", "Bronco")` `### Mustang`

10. **update()**	Updates the dictionary with the specified key-value pairs
11. **values()**	Returns a list of all the values in the dictionary


***

## List

1. **append()**	Adds an element at the end of the list
1. **clear()**	Removes all the elements from the list
1. **copy()**	Returns a copy of the list
1. **count()**	Returns the number of elements with the specified value
1. **extend()**	Add the elements of a list (or any iterable), to the end of the current list
1. **index()**	Returns the index of the first element with the specified value
1. **insert()**	Adds an element at the specified position
1. **pop()**	Removes the element at the specified position
1. **remove()**	Removes the first item with the specified value
1. **reverse()**	Reverses the order of the list
1. **sort()**	Sorts the list

***

## String

1. **count()**	Returns the number of times a specified value occurs in a string
1. **endswith()**	Returns true if the string ends with the specified value
1. **find()**	Searches the string for a specified value and returns the position of where it was found
1. **index()**	Searches the string for a specified value and returns the position of where it was found
1. **join()**	Joins the elements of an iterable to the end of the string
1. **replace()**	Returns a string where a specified value is replaced with a specified value
1. **rfind()**	Searches the string for a specified value and returns the last position of where it was found
1. **split()**	Splits the string at the specified separator, and returns a list
1. **splitlines()**	Splits the string at line breaks and returns a list
1. **strip()**	Returns a trimmed version of the string
1. **translate()**	Returns a translated string

### Verify String Type

1. **isalnum()**	Returns True if all characters in the string are alphanumeric
1. **isalpha()**	Returns True if all characters in the string are in the alphabet
1. **isascii()**	Returns True if all characters in the string are ascii characters
1. **isdecimal()**	Returns True if all characters in the string are decimals
1. **isdigit()**	Returns True if all characters in the string are digits
1. **isidentifier()**	Returns True if the string is an identifier
1. **islower()**	Returns True if all characters in the string are lower case
1. **isnumeric()**	Returns True if all characters in the string are numeric

***

## Tuple 

1. **index()** method finds the first occurrence of the specified value. Raises an exception if the value is not found.
1. **count()** method returns the number of times a specified value appears in the tuple.

***

## Set

1. **add()**	Adds an element to the set
1. **clear()**	Removes all the elements from the set
1. **pop()**	Removes an element from the set
1. **remove()**	Removes the specified element. It will raise an error if the specified item does not exist
1. **discard()** method removes the specified item from the set.
1. **update()**	Update the set with another set or any other iterable

### Set (Uncommon Methods)

1. **difference()**	Returns a set containing the difference between two or more sets
1. **intersection()**	Returns a set, that is the intersection of two or more sets
1. **union()**	Return a set containing the union of sets
1. **symmetric_difference()**	Returns a set with the symmetric differences of two sets
1. **isdisjoint()**	Returns whether two sets have an intersection or not
1. **issubset()**	Returns whether another set contains this set or not
1. **issuperset()**	Returns whether this set contains another set or not

***
