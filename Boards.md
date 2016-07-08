Boards are where the magic happens. Boards in CardCeption are very similar to boards in Trello or JIRA:

![Trello board](http://blog.jumoo.co.uk/wp-content/uploads/2013/05/tumblr_mj5mh8CzwD1s61t6so1_1280.png)
_e.g. Trello board_

Boards have a `name` and a 'description` and contain a list of `lists`.

## Current Functionality 

To use boards, import the board object:

```python
import board as b
```

Boards can be created as follows:  
```python
board_name = b.Board("Board_Name")
```

Descriptions can be added to a board as follows:  
```python
board_name.addDescription("The description goes here.")
```

Lists can be added to a board as follows:  
```python
board.addList("List_Name")
```

The index of any list on a board can be retrieved in the following manner: 
```python
board.getListIndex(list_name)
```

This functionality is largely used to get the index of a list before moving the list's position on the board. 

## Future Functionality
- Ability to add teams to boards
- Ability to link boards and projects
- Ability to create and save board templates