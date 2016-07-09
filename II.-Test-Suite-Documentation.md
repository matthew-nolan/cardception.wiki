# What is the Test Suite? 

`test_suite.py` is a test suite for the CardCeption back end. The CardCeption back-end is developed with Test Driven Development (TDD), and all tests take place in this file.

# How to write unit tests in Test Suite

Each unit test should use error handling with `try-except` blocks. The test should attempt to successfully complete the functionality it describes by creating relevant objects and conducting various operations on them. Once these objects are created and operations complete, a check must be run to ensure that the functionality worked as expected. 

If the functionality worked as expected, the passTest _(test_name)_ method must be called to log a passed test. This function will automatically increment the number of tests conducted, the number of tests passed, and it will add the name of the passed test to a list which can be accessed later. 

If the functionality does not work as expected, proper error handling should be used, and the failTest_(test_name, reason_for_failure)_ method must be called. This function will automatically increment the number of tests conducted, the number of tests passed, and it will add the name of the failed test to a list printed later. 

e.g.:
```python

def canAddBoardToProject():
test_name: "Project: Add a Board to a Project"

	try:
		project = p.Project("test_project")
		project.addBoard("test_board")
		project.addBoard("test_board2")
		boardsList = project.getListOfBoardNames()

		if boardsList[0] == "test_board" and boardsList[1] == "test_board2":
			passTest(test_name)
		else:
			failTest(test_name, "Reason Unknown")
	except:
			failTest(test_name, sys.exc_info()[1])

```

# Functionality

test_suite.**runTestSuite()**  
<tab to=t1>This is the main method of the class. When called, it runs all the unit tests in the file, and returns text-based results of the tests and text-based printout of failed tests.

test_suite.**passTest**_(test_name)_  
Must be called upon successful completion of a unit test. Increments global variables `number_of_passed_tests` and `number_of_tests_run` and adds `test_name` to the global `list_of_tests_passed`.  

test_Suite.**failTest**_(test_name, fail_cause)_  
Must be called after the failed completion of a unit test. Increments global `number_of_tests_run` and adds to the global `failures[test_name] = fail_cause'. 

test_suite.**testResults()**  
Returns the string `x of z tests passed` where x is the number of passed tests, and z is the number of tests run.  

test_suite.**listPassedTests()**  
Returns a text-based list of passed tests, for all the bragging rights.

test_suite.**listFailedTests()**  
Returns a text-based list of failed tests and their causes, for troubleshooting.  

test_suite.**createTestOrganization**_(*num_orgs)_  
Creates test `organization` objects to be used in various unit tests. If called as `createTestOrganization()`, returns a single `organization` object. If called as `createTestOrganization(n)`, where n is an integer, returns a list of n organization objects.  

test_suite.**createTestProject**_(*num_projects)_  
Creates test `project` objects to be used in various unit tests. If called as `createTestProject()`', returns a single `project` object. If called as `createTestProject(n)`, where n is an integer, returns a list of n project objects.  

test_suite.**createTestBoard()**  
Creates and returns a single `board` object to be used in various unit tests.  

test_suite.**createTestCard**_(*num_cards)_  
Creates test `card` objects to be used in various unit tests. If called as `createTestCard()`, returns a card with all attributes populated as:  


    ret = c.Card("test")
    ret.name = "OEM Install Requirements"
    ret.type = "Task"
    ret.description = "This is the ret description"
    ret.estimate = "4"
    ret.tags.append("OEM")
    ret.watchers.append("Stephen")
    ret.assignee = "Matt"
    ret.list = test_list
    ret.board = test_board
    ret.project = test_project
    ret.status = "In Progress"

If called as `createTestCard(n)`, where n is an integer, will return a list of n cards. All attributes will be populated, and the only difference will be the name of the card object. The name will increment as `test_card_i` where i is the index in n.  

test_suite.**createTestList()**  
Creates and returns a single list object for use in various unit tests.  

test_suite.**createPopulatedList**_(num_cards)_  
Creates and returns a populated list containing `num_cards` cards, to be used in various unit tests.  

test_suite.**createTestSeparator()**  
Creates and returns a single separator object to be used in various unit tests. 

# Tests  
Tests are organized by object: 

### Database  

test_suite.**canCreateDB()**
test_suite.**canAddProjectToDB()**
test_suite.**canAddBoardToDB()**
test_suite.**canAddListToDB()**
test_suite.**canAddCardToDB()**  
test_suite.**canEditCardData()** 
test_suite.**canDeleteProjectFromDB()**
test_suite.**canDeleteBoardFromDB()**
test_suite.**canDeleteCardFromDB()**

### Organization  

test_suite.**canCreateOrganization()**  

### Project  

test_suite.**canCreateProject()**  
test_suite.**canAddBoardToProject()**  
test_suite.**canGetListOfBoardNames()** 
test_suite.**canGetProjectDocument()** 

### Board  

test_suite.**canCreateBoard()**  
test_suite.**canAddBoardDescription()**  
test_suite.**canCreateList()**  
test_suite.**canGetListIndex()**  

### List
test_suite.**canAddCardToList()**  
test_suite.**canAddSeparatorToList()**  
test_suite.**canMoveItemToTopOfList()**  
test_suite.**canMoveItemToBottomOfList()**  
test_suite.**canDuplicateItem()**  
test_suite.**canAssignAttributeToAllCardsInList()**  

### Card
test_suite.**canCreateCard()**  
test_suite.**canGetDocument()**  
test_suite.**canAssignCardAttributes()**  
test_suite.**canAssignCardRelationship()**  

### Separator

test_suite.**canCreateSeparator()**  

### Future Functionality

- As functionality increases in CardCeption, managing all unit tests in a single file will become complicated. Future versions of the Test Suite will include multiple files that segment unit tests by class. 