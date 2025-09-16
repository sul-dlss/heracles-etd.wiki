## Context

Do-able by ETD Service Manager.

When an author requests extension or lifting of an ETD embargo, this change can easily be accomplished in Argo. Caveats are:
* **the ETD must be accessioned**
* **for an extension, remember that the maximum combined duration of any embargo - by policy - is two years, unless petitioned by the author and approved by the Committee on Graduate Studies Subcommittee on Exceptions**

### Special notes

If the embargo request doesn't fit the caveats listed above, the embargo can still be changed by a developer, following the [instructions here](https://github.com/sul-dlss/hydra_etd/wiki/Embargo-changes-by-Developer) **Need new link when this page is revised/migrated to the heracles wiki**.

Those requests would typically fall into one of the following categories:
* an embargo change request happens to be caught after Registrar approval but before cataloging/accessioning is complete (this would definitely be a unique request, as such changes are typically not allowed after the student submits an ETD)

## How to complete an embargo change

1. Record the change request by creating a heracles_etd github ticket
2. Find the ETD record in Argo
3. Click the "Open for modification" button (provided its current version is closed and there are no open workflow steps or other errors; if the object is in this state, check with the SDR Operations Manager)
4. In the Modification pop-up window, indicate this changed object as a "minor" version and enter a brief description, e.g., "extended embargo for one year per author's request" or "released embargo early per author's request"
5. Click the "Update embargo" button
6. On the pop-up window, use the date picker to select the new expiration date for the ETD and click "Update embargo"
7. Confirm that the correct date is in place by opening the embargoMetadata datastream and reviewing the XML
8. Click the "Close version" button.
9. Check the ETDs PURL page to ensure that the correct embargo release date is displayed there; if not, click the "Republish" button in Argo and check the PURL page again
10. Close the github ticket

## Additional follow-on tasks, as required
1. If a student requests an embargo extension which fits the following: extension of a 6 month embargo to 1 year, or extension of a 1 year embargo to two years, then the ETD record in the the ETD Management DB should be edited accordingly, as follows:
* Go to: https://etd.stanford.edu/admin/full_submissions
* Locate the ETD by druid search
* Click on "Edit full submissions in the upper right-hand corner of the screen
* Navigate to the Embargo field
* Edit the embargo field as appropriate; for these two use cases the edit should read either "1 year" or "2 years" 
* Save the edit
* You are done. Now the embargo period in the ETD Admin DB will match the DOR record.
2. If a student requests an embargo extension to a **specific date** which is **not** as described in number 1, above (or they request an immediate embargo lift), you can't edit the record in the ETD Management UI, as it will only accept one of the following 3 parameters: "6 months" "1 year" "2 years". 
3. Bottom line, 
* For embargo dates, the DOR record is the canonical record
* This is why it is important to create a github ticket in the hydra_etd repo for each embargo request change that is received, as important backup documentation.