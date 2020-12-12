# Overview

This purpose of this is to provide a test plan including test cases for the system designed. It will indicate and explain the process model to be used for the development of the system.

This document includes
* [Test Strategy](#Test-Strategy)
  * [Scope of Testing](#Scope-of-Testing)
    * [Unit Test](#Unit-Test)
    * [Systems Test](#Systems-Test)
  * [Testing Type](#Testing-Type)
  * [Risks and Issues](#Risks-and-Issues)
* [Test Objectives](#Test-Objectives)
* [Test Criteria](#Test-Criteria)
* [Test Environment](#Test-Environment)
* [Test Cases](#Test-Cases)

## Test Strategy

### Scope of Testing

The defines the integration and system tests that will be conducted. It will include the unit test, and systems test. 

The interfaces between the following subsystems will be tested:

* User registration
* User login
* Restaurants
* Dishes
* Cart
* Checkout

#### Unit Test

Unit test will be performed and broken down by pages.

-----------

**Registration page**

* Verify the fields are taking correct data type and data length
* Verify email entered is valid email
* Verify all required fields are not null
* Verify if invalid characters are entered, error message is displayed
* Verify if fields are left null, error message is displayed
* Verify if incorrect data type and length are entered, error message is displayed
* Verify if “register” button is click, it calls the next action or returns with error message
* Verify “enter” key works correctly
* Verify “backspace” erases text entered
* Verify if data in password field is visible as asterisk or bullet points
* Verify if both passwords entered on the password field matches
* Verify registration page allows to log in simultaneously with different credentials using different browser
* Verify font, text color, and color are as expected

-----------

**Login page**

* Verify user is able to login with valid email address and valid password
* Verify user is unable to login with valid email address and invalid password
* Verify all required fields are not null
* Verify if invalid characters are entered, error message is displayed
* Verify if fields are left null, error message is displayed
* Verify if incorrect data type and length are entered, error message is displayed
* Verify if data in password field is visible as asterisk or bullet points
* Verify login page allows to log in simultaneously with different credentials using different browser
* Verify “enter” key works correctly
* Verify if “login” button is click, it calls the next action or returns with error message
* Verify “backspace” erases text entered
* Verify font, text color, and color are as expected
* Verify user can login after creating account or changing password

---------

**Restaurant page**

* Verify if “search” button is click, it calls the next action or returns with error message
* Verify “enter” key works correctly
* Verify “backspace” erases text entered
* Verify list of restaurants are filterable
* Verify images are showing correctly
* Verify when user hits back button, it does not log them out, and goes back to previous page
* Verify font, text color, and color are as expected

----------

**Dishes page**

* Verify images are showing correctly
* Verify when user hits back button, it does not log them out, and goes back to previous page
* Verify font, text color, and color are as expected
* Verify “your order” section updates when “add to cart” is clicked
* Verify if “Checkout” button is click, it calls the next action or returns with error message

-----------

**Checkout page**

* Verify “your order section” is showing correctly
* Verify when user hits back button, it does not log them out, and goes back to previous page
* Verify font, text color, and color are as expected
* Verify the fields are taking correct data type and data length
* Verify address entered is valid address
* Verify all required fields are not null
* Verify if invalid characters are entered, error message is displayed
* Verify if fields are left null, error message is displayed
* Verify if incorrect data type and length are entered, error message is displayed
* Verify if “confirm order” button is click, it calls the next action or returns with error message
* Verify “enter” key works correctly
* Verify “backspace” erases text entered
* Verify card number field is valid
* Verify if expiration date field is valid
* Verify if CVC field is valid
* Verify card number field is invalid, error message is displayed
* Verify if expiration date field is invalid, error message is displayed
* Verify if CVC field is invalid, error message is displayed

#### Systems test

* Verify ease of navigation
* Verify system is easy to use and is appropriate for target market
* Desktop UI is compliant for most web browser
* UI is easy to use and is appropriate for a computer-literate user without needing additional training on the system

### Testing Type

**1. Function testing**

What | Description
-----|------------
Test Objective | Ensure proper application navigation, data entry, processing, and retrieval
Technique | Expected results returned when valid data is used<br>Error messages are displayed when invalid data is used
Completion Criteria | All test plans have been performed
Special Consideration | Location services isn’t available

**2. UI testing**

What | Description
-----|------------
Test Objective | Properly navigate through the application<br>Objects and characteristics conform to standards
Technique | Create test for each window to verify
Completion Criteria | All test plans have been performed and remain consistent within acceptable standards
Special Consideration | Not all properties can be accessed

**3. Security and access control testing**

What | Description
-----|------------
Test Objective | Verify user can only access functions and data with permission
Technique | Verify user has permission<br>Create test for each user and verify permission<br>Modify user information and re-run test for same user<br>System access
Completion Criteria | All test plans have been performed<br>All API and transactions are as expected
Special Consideration | N/A

### Risks and Issues

* Member lacks required skills for testing web-based application
* Project cannot be completed on time

## Test Objectives

The test objective of Nibble Bytes are as follows:

* Check whether the website runs as expected without any errors or bugs
* Check that the UI is as expected and meet the customer needs
* Verify the usability of the application

## Test Criteria

At least 95% of all test cases must pass. If 40% of the test cases fail, then the test will be suspended until all failed cases has been fixed. 

## Test Environment

Since the web-based application will be through a localhost in the beginning of the development, localhost must be available. Testing will be done manually by a tester. Tester will need a computer that has access to internet, and access to project’s GitHub repository.

## Test Cases

Since some unit tests are similar, test cases for common unit tests will be reused. If there are differences, this will be indicated on the test case.

---------
**Verify fields are taking correct data, data type and data length. Verify enter key and backspace key are functional. Verify buttons are working as expected.**

**Description:** A user entering data in user-input required fields, using enter ley and backspace key of the keyboard, and using the button on the application.

**Precondition:** User has access to web application.

**Assumption:** The User is computer-literate and have all necessary resources and training.

**Test Steps:**

The following will be performed:

1. Enter special characters for string type fields. Enter string on int type fields.
2. Click enter key.
3.Error message must be displayed.
4. Enter data with length 20.
5. Click enter key.
6. Error message must be displayed.
7. Leave fields null.
8. Click button.
9. Error message must be displayed.
10. Input any data.
11. Click backspace key until fields are clear.
12. Input required valid data.
13. Click button.
14. Next action must be triggered.

----------

**Verify both passwords entered in password field matches. Verify data in password is visible as asterisk or bullet points. Verify enter key and backspace key are functional.**

**Description:** A user entering data in password fields.

**Precondition:** User has access to web application.

**Assumption:** The user is computer-literate and have all necessary resources and training. User is in registration page and have entered valid data in all necessary fields other than password.

**Test Steps:**

The following will be performed:

1. Enter desired password on password field.
2. Check if password is visible as asterisks or bullet points.
3. Enter a different password on re-enter password field.
4. Check if password is visible as asterisks or bullet points.
5. Click enter key.
6. Error message must be displayed.
7. Enter desired password on password field.
8. Check if password is visible as asterisks or bullet points.
9. Enter any password on re-enter password field.
10. Check if password is visible as asterisks or bullet points.
11. Click backspace key until fields are clear.
12. Enter same exact password as the password field on re-enter password field.
13. Check if password is visible as asterisks or bullet points.
14. Click “register” button.
15. Next action must be triggered.

-----------

**Verify list of restaurants are filterable. Verify enter key and backspace key are functional.**

**Description:** A user is filtering restaurants.

**Precondition:** User has access to web application.

**Assumption:** The user is computer-literate and have all necessary resources and training. User is in restaurant page.

**Test Steps:**

The following will be performed:

1. Enter a restaurant name.
2. Restaurants should be filtered.
3. Click backspace key.
4. Restaurants should become unfiltered again.

-----------

**Verify “your order” section updates when “add to cart” button is clicked. Verify “Checkout” button is working as expected.**

**Description:** A user is adding meals to its cart.

**Precondition:** User has access to web application.

**Assumption:** The user is computer-literate and have all necessary resources and training. User is in dishes page.

**Test Steps:**

The following will be performed:

1. Select a dish.
2. Click “add to cart”.
3. “Your order” section should display the dish selected as well as the price and total.
4. Select another dish.
5. Click “add to cart”.
6. “Your order” section should display the two dishes selected as well as the prices and total for both dishes.
7. Select another dish.
8. Click “add to cart”.
9. “Your order” section should display the three dishes selected as well as the prices and total for all dishes.
10. Click “checkout” button.
11. Next action must be triggered.

-------------

**Verify “your order” section is showing as expected. Verify fields are taking correct data, data type and data length. Verify enter key and backspace key are functional. Verify “Confirm Order” button is working as expected.**

**Description:** A user is checking out.

**Precondition:** User has access to web application.

**Assumption:** The user is computer-literate and have all necessary resources and training. User have items in cart and is ready to checkout.

**Test Steps:**

The following will be performed:

1. Verify “Your order” section displays all dishes selected as well as the prices and total for all dishes.
2. Enter special characters on Address field.
3. Error message must be displayed.
4. Enter special characters on City field.
5. Error message must be displayed.
6. Enter special characters on State fields.
7. Error message must be displayed.
8. Enter data with length 40 on Address field.
9. Error message must be displayed.
10. Enter data length of 30 on City field.
11. Error message must be displayed.
12. Enter data length of 5 on State fields.
13. Error message must be displayed.
14. Enter string type on credit or debit card field.
15. Error message must be displayed.
16. Enter data length of 20 on credit or debit card fields.
17. Error message must be displayed.
18. Enter string type on expiration date field.
19. Error message must be displayed.
20. Enter data length of 6 on expiration date fields.
21. Error message must be displayed.
22. Enter string type on CVC field.
23. Error message must be displayed.
24. Enter data length of 5 on CVC fields.
25. Error message must be displayed.
26. Enter string characters on Address field.
27. Click backspace key until field is clear.
28. Enter valid address on Address field.
29. Click enter key.
30. Error message must be displayed.
31. Enter string characters on City field.
32. Click backspace key until field is clear.
33. Enter valid city on City field.
34. Click enter key.
35. Error message must be displayed.
36. Enter string characters on State field.
37. Click backspace key until field is clear.
38. Enter valid state on State field.
39. Click enter key.
40. Error message must be displayed.
41. Enter int characters on credit or debit card field.
42. Click backspace key until field is clear.
43. Enter valid number on credit or debit card field.
44. Click enter key.
45. Error message must be displayed.
46. Enter int characters on expiration date field.
47. Click backspace key until field is clear.
48. Enter valid expiration date on expiration date field.
49. Click enter key.
50. Error message must be displayed.
51. Enter int characters on CVC field.
52. Click backspace key until field is clear.
53. Enter valid CVC on CVC field.
54. Click “checkout” button.
55. Next action must be triggered.
