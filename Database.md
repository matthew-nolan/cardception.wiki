CardCeption uses MongoDB. 

## Structure
The structure on the CardCeption server is as follows: 

```
- Organization (db)
    - Team (Collection)
    - Users (Collection)
    - Projects (Collection)
    - Boards (Collection)
``` 

## Data Structures
### Projects
```
{
    "name": "CardCeption MVP",
    "prefix": "MVP"
    "start date": "2016-07-01"
    "due date": "2017-10-01"
    "description: "The ease of Trello, the power of JIRA, the planning of Aha",
    "boards": [
        {
            "name": "Back-End",
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
        },
        {
            "name": "Front-End",
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
        }
    ]
}

```

### Boards

```
{
    "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
    "name": "Back-End",
    "description": "All the back-end work to be done for the CardCeption MVP."
    "lists": [
        {
        "_id": "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
        "name:" "Backlog"
        },
        {
        "_id": "_id:" ObjectID("54c1478ec2341ddf145f62b7"),
        "name: "In Progress"
        },
        "_id": "_id:" ObjectID("54c1328ec2341ddf145f62b7"),
        "name: "Done"
    ],
}
```

