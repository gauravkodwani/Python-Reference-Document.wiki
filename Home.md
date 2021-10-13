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
