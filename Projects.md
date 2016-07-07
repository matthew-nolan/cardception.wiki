Projects are the top level object for planning in CardCeption. Projects contain a list of `boards`, in which further planning can be done. 

Projects have a `name` and a `description`. Each project automatically generates a 3 character `prefix`, consisting of the first three letters of the project name in uppercase. Projects also contain a list of `boards` and `cards`. 

### Current Functionality

To use projects, import the project object:
```python
import project as p
```

Projects can be created as follows:  

```python
project_name = p.Project("Project_Name")
```

Boards can be added to projects as follows:

```python
project_name.addBoard("board_name")
```

All boards in a project can be accessed via:

```python
list_of_boards_in_project = project_name.getListofBoardNames()
'''


### Future Functionality
- The ability to add a start date to a project
- The ability to add an internal due date to a project
- The ability to add an external due date to a project
- Much, much more! 
