`Card`s are work: tasks, epics, stories, or any sliver or shard of work customized and defined by the user. As such, they are powerful objects and contain a plethora of information. 

## Current Functionality

Import a card:
```python
import Card as c
```

`Card`s have the following attributes:

```
card.name = "Name"
card.card_type = "Task"
card.description = "This is the card description"
card.estimate = "4"
card.estimate_type = "Complexity Points"
card.tags.append("OEM")
card.watchers.append("Stephen")
card.assignee = "Matt"
card.list = test_list
card.board = test_board
card.project = test_project
card.status = "In Progress
```

A `Card` can also have a relationship with another card. The available relationships are "Blocks," "relates to," "is parent of," "is child of," "is caused by," or "causes." Circular dependencies are not allowed - e.g. a `Card` cannot be its own parent or cannot block a `Card` it is blocked by. 


## Future Functionality 
- Cards need unique ID's, based on the project in which they were created. 
- A `Card`'s dependencies can be edited or deleted.
- A `Card` should have a date on which it was created, and therefore an age. 
- A `Card` should have an optional due date. 