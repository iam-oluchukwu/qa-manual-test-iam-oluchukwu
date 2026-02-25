# Scenario
You are testing the login functionality of a web application. The login page contains:
- Username field
- Password field  
- Login button
- An error message displayed for invalid login attempts
- A "Remember Me" checkbox
- A "Forgot Password" link

# Task
Write 5-10 test cases for the login functionality, covering both positive and negative scenarios.

Use the following template for each test case:

## Test Case Template
- **Test Case ID:** A unique identifier for the test case
- **Title:** A brief description of the test case
- **Pre-conditions:** Any setup required before running the test
- **Test Steps:** Step-by-step instructions to execute the test
- **Expected Result:** The expected outcome for the test
- **Actual Result:** Leave this blank (to be filled during actual execution)
- **Priority:** Assign a priority (High/Medium/Low)
- **Remarks:** Any additional comments

# Solution
TODO: Your solution goes below
<!-- <Write your solution here> -->

<!-- 
### Test Case 1 

- **Test Case ID:** test-case-1
- **Title:** Verify that the login page is displayed correctly
- **Pre-conditions:** The user is on the login page
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed
  - 3. Verify that the password field is displayed
  - 4. Verify that the login button is displayed
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** All elements are displayed correctly
- **Actual Result:** All elements are displayed as expected
- **Priority:** High
- **Remarks:** This is a critical test case that verifies the basic UI functionality of the login page
-->
# Finalized Test Cases

Below are test cases covering positive and negative scenarios for the login functionality. They include checks for valid and invalid credentials, form validation, session persistence through the “Remember Me” checkbox, and security against SQL injection. Each case follows the provided template.

### Test Case 1

- **Test Case ID:** TC-LGN-001
- **Title:** Successful login with valid credentials
- **Pre-conditions:** A registered user exists with a known username and password. The user is on the login page.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Enter a valid username in the username field.
  - 3. Enter the corresponding valid password in the password field.
  - 4. (Optional) Check the “Remember Me” box if session persistence is required.
  - 5. Click the **Login** button.
- **Expected Result:** The user is authenticated and redirected to the dashboard or home page. No error message is displayed.
- **Actual Result:**
- **Priority:** High
- **Remarks:** Confirms that the basic login flow works correctly with valid credentials.

### Test Case 2

- **Test Case ID:** TC-LGN-002
- **Title:** Login attempt with invalid username or password
- **Pre-conditions:** The user is on the login page. Invalid credentials are known or can be generated.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Enter an invalid username or password.
  - 3. Click the **Login** button.
- **Expected Result:** The login attempt fails, an appropriate error message is displayed (e.g., “Invalid username or password”), and the user remains on the login page.
- **Actual Result:**
- **Priority:** High
- **Remarks:** Ensures that the system correctly handles incorrect login attempts and displays user-friendly error messages without revealing sensitive information.

### Test Case 3

- **Test Case ID:** TC-LGN-003
- **Title:** Username field left blank
- **Pre-conditions:** The user is on the login page.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Leave the username field blank.
  - 3. Enter a valid password in the password field.
  - 4. Click the **Login** button.
- **Expected Result:** The system displays a validation error indicating that the username field is required (e.g., “Username is required”) and does not proceed with authentication.
- **Actual Result:**
- **Priority:** Medium
- **Remarks:** Verifies client-side or server-side validation for a missing username.

### Test Case 4

- **Test Case ID:** TC-LGN-004
- **Title:** Password field left blank
- **Pre-conditions:** The user is on the login page.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Enter a valid username in the username field.
  - 3. Leave the password field blank.
  - 4. Click the **Login** button.
- **Expected Result:** A validation error is displayed stating that the password is required, and the user is not logged in.
- **Actual Result:**
- **Priority:** Medium
- **Remarks:** Ensures proper validation for empty password fields.

### Test Case 5

- **Test Case ID:** TC-LGN-005
- **Title:** Verify “Remember Me” functionality persists session
- **Pre-conditions:** A user account exists. The user is on the login page with cookies enabled.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Enter valid credentials.
  - 3. Check the **Remember Me** checkbox.
  - 4. Click the **Login** button and verify that the user is logged in.
  - 5. Close the browser without logging out.
  - 6. Reopen the browser and navigate to the application.
- **Expected Result:** The user remains logged in without needing to re‑enter credentials, demonstrating that the session is persisted as expected.
- **Actual Result:**
- **Priority:** Medium
- **Remarks:** Validates the “Remember Me” functionality and proper handling of persistent sessions.

### Test Case 6

- **Test Case ID:** TC-LGN-006
- **Title:** Verify “Forgot Password” link navigates to reset page
- **Pre-conditions:** The user is on the login page.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Click the **Forgot Password** link.
- **Expected Result:** The user is redirected to the password recovery page where they can initiate a password reset process.
- **Actual Result:**
- **Priority:** Low
- **Remarks:** Checks navigation and availability of the password recovery process.

### Test Case 7

- **Test Case ID:** TC-LGN-007
- **Title:** Security – SQL injection attempt in login fields
- **Pre-conditions:** The user is on the login page.
- **Test Steps:**
  - 1. Navigate to the login page.
  - 2. Enter a SQL injection payload (e.g., `' OR '1'='1` or similar) into the username and/or password fields.
  - 3. Click the **Login** button.
- **Expected Result:** The application safely rejects the input, displays a generic error message, and does not reveal database information or grant access.
- **Actual Result:**
- **Priority:** High
- **Remarks:** Ensures that the application is resilient against SQL injection attacks and properly sanitizes input.
