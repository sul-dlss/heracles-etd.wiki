## Overview 
This process describes how you can manually submit an ETD as if you were the student.  To complete this process, you will need some minimum required metadata, the original PDFs, and access to the Rails console.  The actual steps require depend on if the Registrar will be able to start the process as normal, which creates the initial dissertation "submission" in our database.  If not, you will have to do this manually via ActiveAdmin and/or the Rails console.  Both are described below.

## Registrar Connections As Normal

1. If the registrar is able to begin the process as normal using the students SUNET, the submission record will be created in the ETD database via the normal method, (POST request to `/etds`), including new object registration with SDR.
2. Find the dissertation by the dissertation_id

```
dissertation_id = 'DISSERTATION_ID'
submission = Submission.find_by!(dissertation_id:)

submission.submitted? # should be false
submission.druid.blank? # should be false
submission.sunetid # should be the student's
submission.orcid # should be the student's (or nil if they have none)
```
3. Review the initial Registrar metadata and readers in ActiveAdmin. Confirm the title, student name, degree, school, department, year, advisors, and readers are correct.
4. Temporarily set the SUNETID of the submissions to yourself (so you can access the submission page and complete it yourself).  You will set it back to the student once you have submitted the page.

```
proxy_sunet = "your_sunet"

submission.update!(sunetid: proxy_sunet)
submission.reload
```

5. Go directly to the ETD submission page as yourself: https://etd.stanford.edu/submissions/DISSERTATION_ID/edit
6. Finish the form:
- Confirm citation details.
- Enter the abstract.
- Confirm formatting.
- Upload the dissertation PDF. 
- Select whether supplemental files are provided and upload them if applicable.
- Select whether permission files are provided and upload them if applicable.
- Accept the Stanford license.
- Select a Creative Commons option. Choose “no Creative Commons license” if appropriate.
- Select an embargo option. Choose “immediately” for no embargo.
- Preview the generated copyright and signature pages.
- Confirm that all student sections show as complete.
- Select “Review and submit” and review the complete submission.
- Click “Submit to Registrar” once

Note that the outgoing PeopleSoft payload to the registrar does not contain sunetid, so retaining your SUNet ID during this operation does not send your identity as the student.

7. Confirm that the application redirects to the submission status page without an error.
8. Verify success with the rails console.

```
submission.reload
submission.submitted?                  # => true
submission.submitted_to_registrar      # => "true"
submission.augmented_dissertation_file.attached? # => true
```

9. Reset the SUNETID back to the original student.

```
student_sunet="STUDENT_SUNETID"
student_orcid="STUDENT_ORCID" # or nil

submission.update!(
  sunetid: student_sunet,
  orcid: student_orcid
)
```

10. Now the normal workflow resumes.

- Wait for PeopleSoft reader and registrar approval callbacks.
- After both readerapproval and regapproval become "Approved" in the database, PeopleSoft processing should automatically create the SDR embargo as needed and enqueue CreateStubMarcRecordJob.
- Monitor the submission in ActiveAdmin and queued work at /jobs.
- When cataloging is complete in Folio, the normal `CatalogStatusJob` should detect this and complete accessioning as normal.


