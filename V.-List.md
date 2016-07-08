A `list` is an object for storing `cards` and `separators`. Lists are useful for grouping and ranking similar cards. 

## Current Functionality

Lists can only be used on boards. Therefore, to use lists:

```python
import Board as b
import List as l
```

Lists can be added to boards as follows:
```python
board_name.addList("List_Name")
```

The index of a list, helpful for moving and doing operations on a list, can be retrieved this way:

```python
board_name.getListIndex("List_Name")
```

`Card`s and `separators` can be added to lists as follows:

```python
list.addSeparator("separator_name")
list.addCard("card_name")
```

`Card`s and `separator`s can be moved to the top or bottom of a list as follows:

```python
list_name.moveItemToTop("name_of_card_or_separator")
list_name.moveItemToBottom("name_of_card_or_separator")
```

`Card`s and `separator`s can also be duplicated:

```python
from_list.duplicateItem(index, to_board, to_list)
```

Sometimes, it can be helpful to conduct bulk edits to all the cards in a list. For example, any value for any attribute may be assigned to all cards on the list as follows:

```python
list_name.assignAttributeToAll("attribute_name", "Value")
``` 


## Future Functionality
- Ability to do more powerful and custom operations on all cards in list
- Ability to move a card or separator to a specific position on a specific list on a specific board. 
- Ability to move a card to the top or bottom of a section (demarcated by a separator)