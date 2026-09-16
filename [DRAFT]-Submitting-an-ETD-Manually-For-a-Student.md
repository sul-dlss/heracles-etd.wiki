## Overview 
This process describes how you can manually submit an ETD as if you were the student.  To complete this process, you will need some minimum required metadata, the original PDFs, and access to the Rails console.  The actual steps required depend on if the Registrar will be able to start the process as normal, which creates the initial dissertation "submission" in our database.  If not, you will have to do this manually via ActiveAdmin and the Rails console.  Both are described below.

## Required Metadata

In order for an ETD to be submitted, metadata and PDFs are required. Some of this metadata is normally provided by the initial PeopleSoft post from the registrar, and some is provided by the student.  If the registrar is involved as normal, they will need to provide the initial information as they normally do; if they are not involved, we will need it to create the submission database record manually.

### Registrar Provided Fields

The following table shows the fields normally provided by the registrar (as documented in the [Submission model](https://github.com/sul-dlss/heracles-etd/blob/main/app/models/submission.rb#L10)).  Values required by the database table/model or by downstream processing are shown with an asterix:

- dissertation_id*
- title*
- etd_type* (from type field, must be either "Thesis" or "Dissertation")
- sunetid*
- name* (student name last, first)
- ps_career (from PeopleSoft academic "career" field, e.g. "Graduate")
- department* (from PeopleSoft program field)
- degree* (see note below)
- major (from PeopleSoft plan field)
- degree*
- provost* (from PeopleSoft vpname field, i.e Vice Provost’s display name. Printed on the generated signature page.)
- sub* (student’s submission deadline)
- univid
- degreeconfyr*
- schoolname*

Readers (see https://github.com/sul-dlss/heracles-etd/blob/main/app/models/reader.rb for allowed values for the roles):
- name (last, first)
- sunetid
- readerrole

Important metadata notes:
- Names should be "Last, First".
- `schoolname` must match one of the values recognized by the MARC generator; otherwise catalog-record creation will fail. The accepted map is in [stub record generator](https://github.com/sul-dlss/heracles-etd/blob/main/app/services/marc/stub_record_generator.rb#L41-L49).
- For a dissertation, `degree` must be equal to `Ph.D.`, `JSD`, `DMA`, or `Engineering`, because [signature-page generation](https://github.com/sul-dlss/heracles-etd/blob/main/app/services/signature_page_service.rb#L5-L10) uses an exact lookup.

### Student Provided Fields

These are provided when the student fills in the submission form. All are required.

- abstract*
- dissertation* (PDF)
- supplemental files (PDFs)
- containscopyright* (boolean checkbox, can be checked or unchecked, but if checked requires permission PDF file)
- sulicense* (boolean checkbox, must be checked)
- cclicense* (creative commons license, which could be none, values 0-6 from drop-down)
- embargo/external release* (from drop-down, must be '1 year', '2 years', 'immediately', '6 months' or 'immediately')

## Process If The Registrar Is Involved As Normal

This is the easier preferred pathway and more closely mimics how the application would normally work.

1. If the registrar is able to begin the process as normal using the students SUNet, the submission record will be created in the ETD database via the normal method, (i.e. a POST request to `/etds`), including new object registration with SDR.
2. You can then find the dissertation by the dissertation_id:

```
dissertation_id = 'DISSERTATION_ID'
submission = Submission.find_by!(dissertation_id:)

submission.submitted? # should be false
submission.druid.blank? # should be false
submission.sunetid # should be the student's
submission.orcid # should be the student's (or nil if they have none)
```
3. Review the initial Registrar metadata and readers in the ETD Admin interfance (https://etd.stanford.edu/admin/submissions). Confirm the title, student name, degree, school, department, year, advisors, and readers are correct.  These should have come from the registrar.
4. Temporarily set the SUNet ID of the submission to your SUNet, or whomever will be manually acting as the student.  This is so you can access the edit submission page as the student and complete it yourself.  You will set it back to the student's SUNet ID once you have submitted the page, so this is only temporary.

```
proxy_sunet = "YOURSUNETID"

submission.update!(sunetid: proxy_sunet)
submission.reload
```

5. Go directly to the ETD submission page as yourself (or ask whomever is proxying to do it): https://etd.stanford.edu/submissions/DISSERTATION_ID/edit and finish the form:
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

Note that the outgoing PeopleSoft payload to the registrar does not contain the SUNet ID, so retaining your SUNet ID in the ETD database during this operation does not send your identity as the student.

6. Confirm that the application redirects to the submission status page without an error and verify success with the Rails console.

```
submission.reload
submission.submitted?                  # => true
submission.submitted_to_registrar      # => "true"
submission.augmented_dissertation_file.attached? # => true
```

7. Reset the SUNet ID in the ETD database back to the original student.

```
student_sunet="STUDENT_SUNETID"
student_orcid="STUDENT_ORCID" # or nil if you don't know it

submission.update!(
  sunetid: student_sunet,
  orcid: student_orcid
)
```

8. Now the normal workflow resumes.

- Wait for PeopleSoft reader and registrar approval callbacks.
- After both readerapproval and regapproval become "Approved" in the database, PeopleSoft processing should automatically create the SDR embargo as needed and enqueue CreateStubMarcRecordJob.
- Monitor the submission in ActiveAdmin and queued work at /jobs.
- When cataloging is complete in Folio, the normal `CatalogStatusJob` should detect this and complete accessioning as normal.

9. You can verify if we are still waiting on the cataloger:

```
FolioChecker.cataloged?(submission:) # false means cataloger hasn't done anything yet, true means they are done, and the automated schedule job should pick it up and start accessioning soon
```

## Process If The Registrar Is NOT Involved

This requires more work, as you need to create the submission in the ETD database directly and provide the approvals manually.

1. Collect the required metadata (see section above), and then create the submission record.  You cannot create the initial submission via the ETD admin interface because the submission requires a druid, and the druid comes from SDR. You must use the Rails console to do this as shown below.  Note that a dissertation_id is required, which is normally provided by the registrar.  If they are unable to provide one, you might need to make something up here, but it must not conflict with any future dissertation ID from the registrar if there will be problems later (since this should be a unique ID).  

```
dissertation_id = "REAL_DISSERTATION_ID" 
actual_sunet = "student_sunet"
student_orcid = nil # or use actual ORCID if you know it
proxy_sunet  = "your_sunet"

raise "Submission already exists" if Submission.exists?(dissertation_id:)

submission = Submission.new(
  dissertation_id:,
  title: "Exact dissertation title",
  etd_type: "Dissertation", # exactly "Dissertation" or "Thesis"
  sunetid: proxy_sunet, # you will change this back to the student SUNETID later
  name: "StudentLast, StudentFirst",
  degree: "Ph.D.",
  schoolname: "School of Engineering",
  department: "Computer Science",
  major: "Computer Science",
  degreeconfyr: "2026",
  provost: "Vice Provost Name",
  ps_career: "GR",
  ps_subplan: nil,
  univid: "REAL_UNIVID",
  orcid: student_orcid
)

registered_object = RegisterService.register(submission:)
submission.druid = registered_object.externalIdentifier

readers = [
  {
    name: "AdvisorLast, AdvisorFirst",
    sunetid: "advisor_sunet",
    readerrole: "Advisor",
    type: "int"
  },
  {
    name: "ReaderLast, ReaderFirst",
    sunetid: "reader_sunet",
    readerrole: "Reader",
    type: "int"
  }
]

readers.each_with_index do |reader, index|
  submission.readers.build(reader.merge(position: index + 1))
end

submission.save!
```

Important metadata notes:
- Names should be "Last, First".
- `schoolname` must match one of the values recognized by the MARC generator; otherwise catalog-record creation will fail. The accepted map is in [stub record generator](https://github.com/sul-dlss/heracles-etd/blob/main/app/services/marc/stub_record_generator.rb#L41-L49).
- For a dissertation, `degree` must be `Ph.D.`, `JSD`, `DMA`, or `Engineering`, because [signature-page generation](https://github.com/sul-dlss/heracles-etd/blob/main/app/services/signature_page_service.rb#L5-L10) uses an exact lookup.

2. Look to the section above about what to do the if registrar is involved.  Follow Steps 5-7 as described.

3. If we do not expect the registrar to post the reader approvals as normal, but we are sure they are done, you can set them manually via the ED admin interface at https://etd.stanford.edu/admin/submissions/DISSERTATION_ID or via the Rails console.  The fields and values to set are:

- Reader approval: 'Approved'
- Last reader action at: current date
- Reader comment: 'none'
- Registrar approval: 'Approved'
- Last registrar action at: current date
- Registrar comment: 'manually set'

Save the submission.

4. Create the embargo and stub Marc records on the Rails console:

```
submission.reload

submission.submitted? # should be true
submission.ready_for_cataloging? # should be true
submission.stub_record_written? # should be false

CreateEmbargo.call(submission.druid, submission.embargo_release_date)
CreateStubMarcRecordJob.perform_later(submission.druid)
```

The last step above starts a job that writes to Folio, waits for import, stores the resulting catalog_record_job_id and folio_instance_hrid, timestamps ils_record_created_at, and updates the SDR catalog link. It can take several minutes, so perform_later is preferable.

5. Verify job completion:

```
submission.reload.attributes.slice(
  "catalog_record_job_id",
  "folio_instance_hrid",
  "ils_record_created_at"
)
```

6. Now the cataloger needs to complete the catalog record in Folio, which will start accessioning via the normal process via `CatalogStatusJob` (run once an hour).  You can verify if we are still waiting on the cataloger:

```
FolioChecker.cataloged?(submission:) # false means cataloger hasn't done anything yet, true means they are done, and the automated schedule job should pick it up and start accessioning soon
```