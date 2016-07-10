CardCeption uses MongoDB. 

## Structure

When a user registers for CardCeption, she either creates or joins an organization. When an organization gets created, it gets its own database on the CardCeption server. That database contains collections for the teams, users, projects, boards, lists, and items of that organization.

Therefore, the structure on the CardCeption server is as follows: 

```
- Organization (db)
    - Organization (Collection)
    - Teams (Collection)
    - Users (Collection)
    - Projects (Collection)
    - Boards (Collection) (contains lists)
    - Items (Collection) (contains both cards and separators)

```  
## Data Structures

### Organization
An organization has a name, a url, (a) team(s), (a) user(s) , and (a) project(s). Users in the organization object 
```
{
    "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
    "name": "CardCeption",
    "url" ""www.cardception.com,
    "teams": [
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Front-End Team"
        },
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Back-End Team"
        }
    ],
    "users": [
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "f_name": "Matt",
            "l_name": "Brightman",
            "admin:" False
        },
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "f_name": "Nat",
            "l_name": "Kitzke"
            "admin:" True
        }
    ],
    "projects": [
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "App"
        },
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Marketing Site"
        }
    ]
}
```
### Teams 
A team 
```
{
    "name": "Awesome Possum",
    "organization": 
    [
        "name": "CardCeption",
        "_id:" ObjectID("54c1478ec2341ddf130f62b7")
    ]
    "members": 
    [
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "f_name": "Matt",
            "l_name": "Brightman"
        }
    ],
    "default_assignee": "Unassigned"
}
```

### Users

```
{
    "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
    "f_name": "Matt",
    "l_name": "Brightman",
    "email": "mattbrigtman09@gmail.com",
    "organizations": [],
    "teams": [],
    "projects": [],
    "assigned_cards": [],
    "watching_cards": []
}
```

### Projects
```
{
    "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
    "name": "CardCeption MVP",
    "prefix": "MVP"
    "teams" : 
    [
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Back-End"
        } 
    ],
    "description: "The ease of Trello, the power of JIRA, the planning of Aha",
    "boards": [
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Back-End"
        },
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Front-End"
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
        "name": "Backlog",
        "items":
            [
                {
                    "_id": ObjectID("54c1478ec2341ddf130f62b7"),
                    "name": "Add a list to the DB"
                },
                    "_id": ObjectID("54c1478ec2341ddf130f62b7"),
                    "name": "Edit a list in a DB"
                }   
            ]
        },
        {
        "_id": "_id:" ObjectID("54c1478ec2341ddf145f62b7"),
        "name": "In Progress",
        "items": []
        }
    ]
}
```

### Items

```
{
    "_id": ObjectID("54c1478ec2341ddf130f62b7"),
    "object": "Card",
    "name": "Integrate MongoDB to CardCeption",
    "description": "Add database functionality to cardCeption back-end using MongoDB",
    "status": "In Progress",
    "id": "MVP-001",
    "estimate": 5,
    "estimate_type": "story points",
    "card_type": "epic",
    "tags": ["database", "MVP"],
    "watchers": [
        {
            "_id: "ObjectID("54c1478ec2341ddf130f62b7")",
            "first_name": "Matt",
            "last_name": "Brightman"
        },
        {
            "_id: "ObjectID("54c1478fd2341ddf130f62q7")",
            "first_name": "Nathaniel",
            "last_name": "Kitzke"
        }
    ],
    "assignee":
        {
            "_id: "ObjectID("54c1478ec2341ddf130f62b7")",
            "first_name": "Matt",
            "last_name": "Brightman"
        }
    "list": 
        {
            "_id: "ObjectID("54c1478ec2341ddf145f62b7")",
            "first_name": "In Progress"
        },
    "board":
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "Back-End",
        },
    "project":
        {
            "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
            "name": "CardCeption MVP",
        },
    "relationships": 
        [
            {
              "blocks": 
                  {
                    "_id:" ObjectID("54c1478ec2341ddf130f62b7"),
                    "name": "CardCeption MVP"
                  }
            },
            {
              "is blocked by": {}
            },
            {
              "relates to": {}
            },
            {
              "is child of": {}
            },
            {
              "is parent of": {}
            },
            {
              "is caused by": {}
            },
            {
              "causes": {}
            }
        ]
}

```

## Current Functionality
A new database must be created on the CardCeption server for each _new_ organization:
```python
from pymongo import MongoClient
import db

db.createDB(organization_name)
```

To add objects like projects, boards, lists, or cards to a collection:
```python
db.add(object_name, to_db, to_collection)
```

To delete objects from a collection:
```python
db.delete(object_name, from_db, from_collection)
```

## Future Functionality
- Ability to edit values from documents
- Bulk actions on collections