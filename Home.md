Welcome to the todos-tests wiki!

# Add todo
## Scenario 1
**Name: user is able to create todo**

**Steps**:
1. Go to https://todomvc.com/examples/angular2/
2. Type “Add water” to input line
3. Press Enter button

**Expected result:** “Add water” todo is added. Counter shows “1 item left”


## Scenario 2
**Name**: todo should not be added with non-ASCII encoding

**Steps**:
1. Go to https://todomvc.com/examples/angular2/
2. Type some text which contains non-ASCII symbols, e.g.  'Add ¬ appel'
3. Press Enter button

**Expected result**:  non-ASCII symbols should be removed, “Add appel” todo should be displayed

## Scenario 3
**Name**: the same todos should not be allowed

**Steps**: 
1. Go to  https://todomvc.com/examples/angular2/
2. Type “Add apple” to input line
3. Press Enter button
4. Type “Add apple” to input line
5.  Press Enter button

**Expected result:** user is presented with error message or notification that he’s trying to add the same todo he/she already has, e.g. “You have already added this todo to your list”

## Scenario 4
**Name:** user is able to create empty todo

**Steps:** 
1. Go to  https://todomvc.com/examples/angular2/
2. Press Enter

**Expected result:** empty todo is created


# Complete todo
## Scenario 5

**Name:** user is able to complete todo

**Steps:** 
1. Go to  https://todomvc.com/examples/angular2/
2. Type “Add water” to input line
3. Press Enter button
4. Mark “Add water” as checked

**Expected result: **“Add water” is crossed out. Counter shows “0 item left”

# Delete todo
## Scenario 6
**Name:** user is able to delete todo

**Steps:**
1. Go to  https://todomvc.com/examples/angular2/
2. Type “Add water” to input line
3. Press Enter button
4. Type “Add apple”
5. Press Enter button
6. Hover with a mouse the first item on the list
7. Press X button

**Expected result:** “Add water” todo is deleted. “Add apple” todo is shown. Counter shows “1 item left”

# Edit todo
## Scenario 7
**Name**: user is able to edit todo

**Steps:** 
1. Go to  https://todomvc.com/examples/angular2/
2. Type “Add water” to input line
3. Press Enter button
4. Double click on “Add water” todo
5. Type “ and food”
6. Press Enter button

**Expected result:** “Add water and food” todo is shown.

## Scenario 8
**Name**: user should not be able to have two the same todos

**Steps**: 
1. Go to  https://todomvc.com/examples/angular2/
2. Type “Add water” to input line
3. Press Enter button
4. Type “Add apple” to input line
5. Double click on “Add water” todo
6. Remove “Add water” text 
7. Type “Add apple”
8. Press Enter button

**Expected result:** user is presented with error message or notification that he’s trying to add the same todo he/she already has, e.g. “You have already added this todo to your list”


