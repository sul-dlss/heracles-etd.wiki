# Blank Abstract Error Description

Users should not be able to save an ETD with a blank abstract, but this sometimes appears to occur, which generates an HB alert like this as a warning: https://app.honeybadger.io/projects/55164/faults/128474364/01KKKRE6AZ8WNNW7BNV44WNTKM

This doesn't mean that an actual error occurred, the HB alert is meant as a notice that something might be amiss.  We have spent time trying to figure how this is happening, because it should not be possible, but it still seems to occur periodically.

If it occurs:

- Find the disseration_id in the HB alert - it will be in the URL that triggered the error and also in the HB context.
- Go to the ETD database (https://etd.stanford.edu/admin/submissions) and check the status of the dissertation to verify if there is an abstract.
- To do this, search by the dissertation id, then click on the id (in the first column of the table) to view the details in the admin interface (including the presence of the abstract, if has been submitted to the registrar, and if it has been approved).  You can also click the druid to see the object in Argo or the dissertation id to see the ETD view.

If there is an abstract, no remediation action should be needed. If there is no abstract and it has been submitted to the registrar, this will require remediation, as outlined below.

# Problems to Remediate
* The ETD has no abstract.
* The ETD errors out and can't move to the "create stub Marc record" step. 

# How to Remediate the Errors

* The ETD service manager can manually edit the ETD in the admin UI to add the abstract. 

<img width="2070" height="305" alt="Screenshot 2026-07-14 at 9 47 09 AM" src="https://github.com/user-attachments/assets/2b7afcba-f394-441d-b95c-8dfcb9465ae9" />

* By standing agreement with the Registrar for missing abstarcts, find the abstract in the body of the ETD PDF and copy/paste it into the abstract field in the admin database.
* Next, manually trigger the "Create a MARC record" job by pressing the "OK" button as depicted in the screenshot below. 
* The button is shown next to the "Edit" button when viewing submission details. When clicked, it shows confirmation, and when the job is queued, it shows a message. See below for an example:

<img width="764" height="285" alt="Screenshot 2026-07-14 at 9 05 13 AM" src="https://github.com/user-attachments/assets/18628b65-e27c-40c4-93ed-04e56c125d87" />

* Note, this button will only be shown if the reader/registrar approvals are incomplete, and there isn't already a catalog ID in the ETD database.


