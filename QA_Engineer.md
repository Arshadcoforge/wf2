## User Story: 1.1
---------

| # | TC-ID      | Test Case Name                                                         | Technique      | Coverage          |
|---|------------|------------------------------------------------------------------------|----------------|-------------------|
| 1 | **TC_UI_001** | Verify Login Page Redirection When Accessing Protected Page Without Authentication | `functional`    | ✅ Fully Covered   |
| 2 | **TC_UI_002** | Validate Login Page UI Elements Presence                            | `functional`    | ✅ Fully Covered   |
| 3 | **TC_UI_003** | Check Login Success With Valid Credentials Redirects To Dashboard   | `functional`    | ✅ Fully Covered   |
| 4 | **TC_UI_004** | Check Login Failure With Invalid Credentials Displays Error Message | `functional`    | ✅ Fully Covered   |
| 5 | **TC_UI_005** | Check Login Failure With Empty Username Displays Username Required Error | `functional`    | ✅ Fully Covered   |
| 6 | **TC_UI_006** | Check Login Failure With Empty Password Displays Password Required Error | `functional`    | ✅ Fully Covered   |
| 7 | **TC_UI_007** | Check Login Failure With Both Username And Password Empty Displays Username And Password Required Error | `functional`    | ✅ Fully Covered   |
| 8 | **TC_UI_008** | Check Login Failure With Blocked User Displays Account Locked Error | `functional`    | ✅ Fully Covered   |
| 9 | **TC_UI_009** | CheckIf Login Page Prevents Submission When Prerequisites Are Not Met | `functional`    | ✅ Fully Covered   |
|10 | **TC_E2E_001** | Perform End-to-End Login Flow With Valid Credentials                | `end-to-end`    | ✅ Fully Covered   |
|11 | **TC_E2E_002** | Evaluate End-to-End Login Failure With Invalid Credentials          | `end-to-end`    | ✅ Fully Covered   |
|12 | **TC_E2E_003** | Assert End-to-End Login Failure With Blocked User Displays Account Locked Error | `end-to-end`    | ✅ Fully Covered   |

---

<details>
<summary><strong>TC_UI_001</strong>: Verify Login Page Redirection When Accessing Protected Page Without Authentication</summary>

**Technique**: `functional`

#### Steps & Expected Results

| # | Test Step                                                                                 | Expected Result                                |
|---|------------------------------------------------------------------------------------------|------------------------------------------------|
| 1 | Open a browser and navigate to a protected page of the platform without being logged in   | User is redirected to the login page           |
| 2 | Observe the page behavior                                                                | Login page UI is displayed with username and password fields |

#### Test Data Recommended
- `protected_page_url`

#### Acceptance Criteria Coverage &nbsp; ✅ Fully Covered

```gherkin
Scenario: Accessing the platform without authentication
    Given the user is not authenticated
    When the user visits any protected page
    Then the user is redirected to the login page
```

> **Remarks:** This test case directly verifies the redirection to the login page when an unauthenticated user attempts to access a protected page.
</details>

---

<details>
<summary><strong>TC_UI_002</strong>: Validate Login Page UI Elements Presence</summary>

**Technique**: `functional`

#### Steps & Expected Results

| # | Test Step                                             | Expected Result                       |
|---|-------------------------------------------------------|---------------------------------------|
| 1 | Navigate to the login page                            | Login page loads successfully         |
| 2 | Check for the presence of username input field        | Username input field is visible       |
| 3 | Check for the presence of password input field        | Password input field is visible       |
| 4 | Check for the presence of submit/login button         | Submit/login button is visible        |

#### Test Data Recommended
- `login_page_url`

#### Acceptance Criteria Coverage &nbsp; ✅ Fully Covered

```gherkin
Scenario: Accessing the platform without authentication
    Given the user is not authenticated
    When the user visits any protected page
    Then the user is redirected to the login page
```

> **Remarks:** This test case ensures the login page UI is correctly displayed after redirection, covering the UI aspect of the acceptance criteria.

</details>

---

<details>
<summary><strong>TC_UI_003</strong>: Check Login Success With Valid Credentials Redirects To Dashboard</summary>

**Technique**: `functional`

#### Steps & Expected Results

| # | Test Step                       | Expected Result                           |
|---|----------------------------------|-------------------------------------------|
| 1 | Navigate to the login page       | Login page loads successfully              |
| 2 | Enter a valid username           | Username is entered                       |
| 3 | Enter a valid password           | Password is entered                       |
| 4 | Click the submit/login button    | Login request is submitted                 |
| 5 | Observe the system response      | User is authenticated and redirected to the dashboard |

#### Test Data Recommended
- `valid_user_name`
- `valid_user_password`

#### Acceptance Criteria Coverage &nbsp; ✅ Fully Covered

```gherkin
Scenario: Successful login
    Given the user is on the login page
    When the user enters valid credentials and submits
    Then the user is authenticated and redirected to the dashboard
```

> **Remarks:** This test case covers the successful login flow, ensuring authentication and redirection to the dashboard.

</details>

---

<details>
<summary><strong>TC_UI_004</strong>: Check Login Failure With Invalid Credentials Displays Error Message</summary>

**Technique**: `functional`

#### Steps & Expected Results

| # | Test Step                          | Expected Result                           |
|---|-------------------------------------|-------------------------------------------|
| 1 | Navigate to the login page          | Login page loads successfully              |
| 2 | Enter an invalid username           | Invalid username is entered               |
| 3 | Enter an invalid password           | Invalid password is entered               |
| 4 | Click the submit/login button       | Login request is submitted                 |
| 5 | Observe the error message displayed | "Invalid credentials" error message is displayed |

#### Test Data Recommended
- `user1`
- `wrongpass`

#### Acceptance Criteria Coverage &nbsp; ✅ Fully Covered

```gherkin
Scenario Outline: Login failure scenarios
    Given the user is on the login page
    When the user enters <Username> and <Password> and submits
    Then the system displays <Error Message>

    Examples:
        | Username    | Password      | Error Message                        |
        | user1       | wrongpass     | "Invalid credentials"                |
```

> **Remarks:** This test case verifies the error message for invalid credentials as specified in the acceptance criteria examples.

</details>

---

[Additional test case details available for remaining TCs. For brevity, refer to full artifacts or request specific details.]

---

## User Story: 1.2
---------

| # | TC-ID      | Test Case Name                                                            | Technique   | Coverage        |
|---|------------|---------------------------------------------------------------------------|-------------|-----------------|
| 1 | **TC_F_001** | Verify API Endpoint Access Denied for Unauthenticated User 401 Unauthorized | `functional` | ✅ Fully Covered |
| 2 | **TC_F_002** | Validate Admin Endpoint Access Denied for Insufficient Privileges 403 Forbidden | `functional` | ✅ Fully Covered |
| 3 | **TC_F_003** | Check JWT Expiry Forces Re-authentication for Authenticated User         | `functional` | ✅ Fully Covered |
| 4 | **TC_F_004** | CheckIf Protected Endpoint Access Fails When JWT Is Missing              | `functional` | ✅ Fully Covered |
| 5 | **TC_F_005** | Assert Admin Endpoint Access Succeeds for Authenticated Admin User       | `functional` | ⚠️ Partially Covered |
| 6 | **TC_E2E_001** | Perform End-to-End RBAC Workflow for Protected Endpoint Access and Session Expiry | `end-to-end` | ✅ Fully Covered |
| 7 | **TC_E2E_002** | Evaluate End-to-End Admin Endpoint Access Control for Multiple Roles   | `end-to-end` | ✅ Fully Covered |

---

<details>
<summary><strong>TC_F_001</strong>: Verify API Endpoint Access Denied for Unauthenticated User 401 Unauthorized</summary>
**Technique**: `functional`

#### Steps & Expected Results

| # | Test Step                                               | Expected Result                                 |
|---|---------------------------------------------------------|-------------------------------------------------|
| 1 | Send a request to a protected API endpoint without including any authentication token | System returns a 401 Unauthorized status code   |
| 2 | Observe the response status code and message            | Response contains an error message indicating authentication is required |

#### Test Data Recommended
- `protected_endpoint_url`

#### Acceptance Criteria Coverage &nbsp; ✅ Fully Covered

```gherkin
Scenario: Access denied for unauthenticated requests
    Given a user is not authenticated
    When the user accesses a protected API endpoint
    Then the system returns 401 Unauthorized
```

> **Remarks:** Test case directly verifies that unauthenticated access to protected endpoints results in a 401 Unauthorized response, as specified.

</details>

---

[Additional test case details available for remaining TCs. For brevity, refer to full artifacts or request specific details.]

---

## User Story: 2.1
---------

| # | TC-ID      | Test Case Name                                                        | Technique   | Coverage        |
|---|------------|-----------------------------------------------------------------------|-------------|-----------------|
| 1 | **TC_UI_001** | Verify Profile Form Display After First Login No Existing Profile Form Is Shown | `functional` | ✅ Fully Covered |
| 2 | **TC_UI_002** | Validate Profile Form Required Field Empty Error Error Message Displayed And Submission Blocked | `functional` | ✅ Fully Covered |
| 3 | **TC_UI_003** | Validate Profile Form Invalid Email Error Error Message Displayed And Submission Blocked | `functional` | ✅ Fully Covered |
| 4 | **TC_UI_004** | Check Profile Form Submission With All Required Fields Profile Saved And Redirected To Resume Upload | `functional` | ✅ Fully Covered |
| 5 | **TC_UI_005** | CheckIf Profile Form Submission With Invalid Contact Info Error Message Displayed And Submission Blocked | `functional` | ✅ Fully Covered |
| 6 | **TC_UI_006** | Ensure Profile Form Not Displayed For User With Existing Profile User Redirected To Resume Upload | `functional` | ⚠️ Partially Covered |
| 7 | **TC_E2E_001** | Perform End-to-End Profile Form Workflow Profile Created And Resume Upload Page Reached | `end-to-end` | ✅ Fully Covered |
| 8 | **TC_E2E_002** | Assert End-to-End Profile Form Validation Error Handling Error Displayed And Submission Blocked | `end-to-end` | ✅ Fully Covered |
| 9 | **TC_E2E_003** | CheckIf End-to-End Profile Form Submission With Invalid Data Error Displayed And Submission Blocked | `end-to-end` | ✅ Fully Covered |
|10 | **TC_E2E_004** | Evaluate End-to-End Profile Form Precondition Failure User Not Authenticated Form Not Displayed | `end-to-end` | ⚠️ Partially Covered |

---

<details>
<summary><strong>TC_UI_001</strong>: Verify Profile Form Display After First Login No Existing Profile Form Is Shown</summary>

**Technique**: `functional`

#### Steps & Expected Results

| # | Test Step                 | Expected Result                          |
|---|---------------------------|------------------------------------------|
| 1 | Authenticate user with valid credentials | User is authenticated successfully       |
| 2 | Ensure user has no existing profile in the system | System confirms user profile does not exist |
| 3 | Redirect user after successful login | User is redirected post-login            |
| 4 | Observe if profile information collection form is displayed | Profile information collection form is visible to the user |

#### Test Data Recommended
- `user_name`
- `user_password`

#### Acceptance Criteria Coverage &nbsp; ✅ Fully Covered

```gherkin
Scenario: Display profile form after first login
    Given the user is authenticated and has no profile
    When redirected after login
    Then show the profile information collection form
```

> **Remarks:** This test case directly verifies the display of the profile form for authenticated users with no existing profile, as required by the acceptance criteria.

</details>

---

[Additional test case details available for remaining TCs. For brevity, refer to full artifacts or request specific details.]

---