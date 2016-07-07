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

# Tests  
Tests are organized by object: 

## Database  

test_suite.**canAddCardToDB()**  
test_suite.**canEditCardData()**  

## Organization  

test_suite.**canCreateOrganization()**  

## Project  

test_suite.**canCreateProject()**  
test_suite.**canAddBoardToProject()**  
test_suite.**canGetListOfBoardNames()**  

## Board  

test_suite.**canCreateBoard()**  
test_suite.**canAddBoardDescription()**  
test_suite.**canCreateList()**  
test_suite.**canGetListIndex()**  

## List
test_suite.**canAddCardToList()**  
test_suite.**canAddSeparatorToList()**  
test_suite.**canMoveItemToTopOfList()**  
test_suite.**canMoveItemToBottomOfList()**  
test_suite.**canDuplicateItem()**  
test_suite.**canAssignAttributeToAllCardsInList()**  

## Card
test_suite.**canCreateCard()**  
test_suite.**canGetDocument()**  
test_suite.**canGetCardUniqueID()**  
test_suite.**canAssignCardAttributes()**  
test_suite.**canAssignCardRelationship()**  

## Separator

test_suite.**canCreateSeparator()**  

### Future Functionality

- As functionality increases in CardCeption, managing all unit tests in a single file will become complicated. Future versions of the Test Suite will include multiple files that segment unit tests by class. 