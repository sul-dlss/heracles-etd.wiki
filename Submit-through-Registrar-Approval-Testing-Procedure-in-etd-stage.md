Do-able by ETD Service Manager.

Here is the test procedure we use for verifying the hydra_etd application functions as expected for student submission through Registrar approval **ONLY**. This was defined and tested in August 2020.

# Assumptions

* We use the https://etd-stage.stanford.edu/admin/submissions and https://etd-stage.stanford.edu/submit/ environments for this testing.
* We do not require the Registrar or other parties beyond DLSS to participate.
* Testing is done by a Service Manager/Product Owner.

# Process

1. Go to https://etd-stage.stanford.edu/admin/submissions and select "New Submission" in the upper right-hand corner.
1. Create a new submission by populating the fields listed below as follows:
    1. Enter Dissertation ID. Any number is ok; doesn't need to be 10 digits.
    1. Enter a Druid using the following syntax - druid:aa123bb4567
    1. Enter a Student Name. Fictitious is ok.
    1. Enter ETD type. Either Dissertation or Thesis.
    1. Enter a Title. Fictitious is ok; it must be unique in the system.
    1. Enter Sunetid. Use yours, or you won't be able to do the steps done by the Student.
    1. At the bottom of the screen, select "Update Submission."
1. If desired for testing purposes (such as verifying that the signature page is properly generated), readers can be added to the test ETD you have created. To do so, follow the documentation to [add a reader](https://github.com/sul-dlss/hydra_etd/wiki/Adding-readers-to-an-ETD-submission).
1. The Dissertation ID will now be hyperlinked to the application UI for the student. Click on it. It will take you to the page a student would use for the ETD you have just created: https://etd-stage.stanford.edu/submit/(identifier).
1. Walk through each student submission step as if you were the student, up through and including submit. 
    1. Steps can be varied if you wish to test the different options provided and/or view the different dialog boxes that a student will see when they
    are going through the submission process themselves. 
    1. Follow the instructions and move through each submit step in succession, using sample files you have created for this purpose. 
    1. Watch as the Progress box on the right-hand side of the UI displays a green check each time you successfully complete a step.
    1. Remember to submit your dissertation or thesis.
1. Return to: https://etd-stage.stanford.edu/admin/submissions. 
1. Select the Dissertation ID you just created, to be taken to the record view page for that ETD. In the upper right-hand corner, select "Edit Submission."
1. Modify the following fields:
    1. In Readerapproval, enter: Approved.
    1. In Last reader action at, select today's year, month and day. You can leave time off; it will default to 00:00.
    1. At the bottom of the screen, select "Update Submission."
1. Return to the student submission UI by clicking on the hyperlinked Dissertation ID. Check the Progress box to make sure you can see the green check next to "Verified by Final Reader"
1. Return to: https://etd-stage.stanford.edu/admin/submissions. 
1. Select the Dissertation ID you just created, to be taken to the record view page for that ETD. In the upper right-hand corner, select "Edit Submission"
1. Modify the following fields:
    1. In `regapproval`, enter: Approved.
    1. In Last registrar action at, select today's year, month, day and time. (You can leave time off;  it will default to 00:00)
    1. At the bottom of the screen, select "Update Submission."
1. Return to the submission UI by clicking on the hyperlinked Dissertation ID. Check the Progress box to make sure you can see the green check next to "Approved by Registrar"
1. Congratulations! You have now completed the Submit through Registrar Approval Testing Procedure.

Note:  this does NOT:
- register the object in DOR
