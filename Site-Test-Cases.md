# Page Functionality
<ol>
    <li>From a private browsing session(to discount cookies) try to navigate to <a href="https://is668projectgradebook.pythonanywhere.com/student">students page</a>, verify that page forces login</li>
    <li>Enter credentials, verify that you can navigate through the site</li>
    <li>Log out, then try to go back to <a href="https://is668projectgradebook.pythonanywhere.com/student">students page</a>, verify that you are forced to log in again</li>
</ol>

# Entities
Tests to be conducted per entity:
<ol>
    <li>Add an entity</li>
    <li>Update an entity</li>
    <li>After update create a new entity, verify that modale box does not have prepopulated values in it</li>
    <li>Delete an entity</li>
    <li>Archive an entity</li>
    <li>UnArchive an entity</li>
</ol>
For all of the above verify that site behaves as expected, verify that error logs do not contain errors from the actions above.<br><br>

Perform the tests outlined above for the following:<br>
<ol>
    <li>Student</li>
    <li>Class</li>
    <li>Assignment</li>
</ol>

# Entity Relationship Tests
<ol>
    <li>Add student to class roster, verify that assignments are automatically populated in gradebook (default will be zero.</li>
    <li>Remove a student from class roster, verify in gradebook that student is gone. Re-add student to class roster, verify in gradebook that student is back in with assignments created (defaulting to 0)</li>
    <li>Add and remove assignments, confirm in that expected functionality exists in gradebook</li>
</ol>