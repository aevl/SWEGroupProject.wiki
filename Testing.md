Unit Test Scenarios:

Log in / out
    Entry into text boxes:
        No username input, valid / invalid password
        No password input, valid / invalid username
        Valid username, valid / invalid password
        SQL injection ’OR 1=1 --  into username, invalid password (sanitizing input?)
        Input exceeding character limit for database storage

    Execute logout function then use back button in browser (clearing browser cache?)

    Log in with a browser. Log in with another browser.
        If logged in with both browsers, log out with one and navigate to restricted page to current access level with the other

Registering
    Pressing SUBMIT multiple times for one form
    Submitting blank fields
    Submitting SQL to erroneously edit database
    Register two accounts with username and password

Delete Account
    Delete one of two accounts that have identical username and password

File Upload
    Upload format: jpg, obj, docx, pdf, c, php, mp3, wav
    Upload php file and navigate to it via address bar (is php executed?)
    Upload very large file and abort midway through
    Upload very small file ; upload blank file
    Upload corrupt file and see how it’s displayed
    Submit form with no file
    Submit directory to be uploaded
    Select file to upload, delete file, then submit form with file that no longer exists

Account Access Restriction
    Navigate via URL to page restricted to current access level
    Navigate via URL to page unrestricted to to current access level

Site Search
    Enter blank search parameters
    Enter *, other SQL
    Enter relevant search parameters
    Enter nonsensical search parameters


Regression Testing Plan:
    Regression testing shall be performed individually by each participant in creation of new code with the following procedure: 1. Create a new account 2. Check integration of system with newly implemented addition 3. Cry if it fails.

Integration Testing Plan:
    Integrative testing shall be performed in conjunction with regressive testing. Integrative testing shall include assurance that the database, user interface, and mediating php performs in accordance with requirement fulfillment. At the discretion of the author of newly implemented code, any combination of unit tests may be performed in order to ascertain whether or not 1. newly implemented code has broken system functionality, system component functionality, or system-system functionality and 2. the system as a whole performs in accordance with requirement fulfillment.