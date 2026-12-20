# Bug Report: Login Validation Issue

## Bug ID
BUG-001

## Bug Title
Login system accepts invalid credentials without proper authentication.

## Module
User Authentication – Login

## Environment
- Operating System: Windows 11
- Browser: Google Chrome
- Testing Type: Functional Testing

## Preconditions
- User is on the application login page.
- A valid username is available.

## Steps to Reproduce
1. Open the application login page.
2. Enter a valid username.
3. Enter an incorrect password.
4. Click the Login button.

## Expected Result
The system should reject the incorrect credentials and display an appropriate error message.

## Actual Result
The system displays an authentication error message and prevents access.

## Test Result
Pass – the system correctly rejects invalid credentials.

## QA Assessment
The authentication validation behaved as expected during this test. No defect was confirmed by this test case.

## Skills Demonstrated
- Functional testing
- Negative testing
- Authentication validation
- Test result analysis
- Clear QA documentation
