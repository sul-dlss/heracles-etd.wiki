# About this wiki

This wiki is a combination of service manager and developer documentation.

Initial entries were copied from the legacy [Hydra ETD wiki](https://github.com/sul-dlss-deprecated/hydra_etd/wiki). Note that that Hydra ETD contains numerous pages that were considered obsolete and not copied.

# ETD Service Overview

Electronic Theses and Dissertations (ETD) at Stanford is a joint service involving Stanford Libraries and the Office of the University Registrar that launched in Fall 2009. Teams from both organizations developed a program, with supporting policies, workflows and software, to enable the submission, processing, online availability, and preservation of theses and dissertations in digital form produced by Stanford students. University IT's Administrative Services is a third partner who oversees PeopleSoft/Axess integration points with the ETD application. The ETD application is used by Stanford students for the submission of PhD dissertations and Engineering Masters Theses **only**.

- [ETD Confluence Wiki](https://consul.stanford.edu/display/ETD/Electronic+Theses+and+Dissertations)
- [ETD Service Support Outline](https://consul.stanford.edu/display/ETD/ETD+Service+Support+Outline)
- [ETD Team Drive](https://drive.google.com/drive/folders/0AAul7ggVDZw5Uk9PVA)
- [Key Points in ETD History](https://consul.stanford.edu/display/ETD/Key+Points+in+ETD+History)

# ETD Application Overview

[Heracles ETD](https://github.com/sul-dlss/heracles-etd) is a Rails application for ETD deposit into SDR, with a GUI for student workflow. It utilizes a local database, exchanges data with PeopleSoft, and interacts with SDR via the SDR API.

An ETD is initiated by an HTTP POST (using SOAP!) from PeopleSoft. The data from this POST from is put into the ETD application database and a new DOR object is registered. The student interacts with the application the "submit" view;  when they "submit" their ETD, a SOAP request is sent to PeopleSoft, and the etdSubmitWF is updated to show the submit step has been completed. The ETD's Readers then approve the ETD (or not) - which we get as another POST from PeopleSoft, and we update an etdSubmitWF step. Then the Registrar approves (or not), etc.  When the ETD has been approved by the Registrar, we get a stub marc record to our ILS (Symphony) so the ETD can be cataloged. After the ETD is cataloged, the ETD app prepares the DOR object for accessioning and then kicks off accessioning.   See the README for more information.

Heracles ETD is the successor to [Hydra ETD](https://github.com/sul-dlss/hydra_etd) which was retired in September 2025. This change was made at the time of the GUI re-write to provide a clean, maintainable codebase.

- [README](https://github.com/sul-dlss/heracles-etd/blob/master/README.md)
- [ETD Devops Docs](https://github.com/sul-dlss/DevOpsDocs/tree/master/projects/etd/heracles-etd)
- [Working with an ETD](https://github.com/sul-dlss/heracles-etd/wiki/Working-with-an-ETD)

## Workflows

- [ETD Submission Workflow](https://consul.stanford.edu/display/ETD/ETD+Submission+Workflow)

## Service Manager

- [ETD Management UI Overview](https://github.com/sul-dlss/heracles-etd/wiki/ETD-Management-UI-Overview)
- [ETD troubleshooting guide](https://github.com/sul-dlss/heracles-etd/wiki/ETD-troubleshooting-guide) - for the ETD Service Manager
- [Quarterly reports](https://github.com/sul-dlss/heracles-etd/wiki/Quarterly-reports)
- [Registrar approval process in Axess](https://github.com/sul-dlss/heracles-etd/wiki/Registrar-approval-process-in-Axess)
- [Special student requests & Registrar collaboration](https://github.com/sul-dlss/heracles-etd/wiki/Special-student-requests-&-Registrar-collaboration)
- [Stakeholder communications](https://github.com/sul-dlss/heracles-etd/wiki/Stakeholder-communications)
- [Supplemental files exceeding 20 in number and or 1 GB each max](https://github.com/sul-dlss/heracles-etd/wiki/Supplemental-files-exceeding-20-in-number-and-or-1-GB-each-max)
- [Workgroup management](https://github.com/sul-dlss/heracles-etd/wiki/Workgroup-management)

## Remediation

### Do-able by Service Manager

- [Accommodating author name change requests](https://github.com/sul-dlss/heracles-etd/wiki/Accommodating-author-name-change-requests)
- [ETD Pullbacks & Takedowns](https://github.com/sul-dlss/heracles-etd/wiki/ETD-Pullbacks-&-Takedowns)
- [Adding readers to an ETD submission](https://github.com/sul-dlss/heracles-etd/wiki/Adding-readers-to-an-ETD-submission)
- [Creating a DOI for an ETD submitted prior to 18 Sept 2025](https://github.com/sul-dlss/heracles-etd/wiki/Creating-a-DOI-for-an-ETD-submitted-prior-to-18-September-2025) - requires other staff assistance
- [Editing the ETD production DB](https://github.com/sul-dlss/heracles-etd/wiki/Editing-the-ETD-production-DB)
- [ETD embargo change requests](https://github.com/sul-dlss/heracles-etd/wiki/ETD-embargo-change-requests)
- [Re-post ETD per Registrar request](https://github.com/sul-dlss/heracles-etd/wiki/Re-post-ETD-per-Registrar-request-in-prod-or-in-test)
- [Checking on a blank abstract error in production](https://github.com/sul-dlss/heracles-etd/wiki/Blank-Abstract-Error)

### Requires Dev Help

- [Verify Augmented PDF](https://github.com/sul-dlss/heracles-etd/wiki/Verify-augmented-pdf)
- [Fix Augmented PDF and or "Signature Pages"](https://github.com/sul-dlss/heracles-etd/wiki/Fix-Augmented-PDF-and-or-%22Signature-Pages%22)
- [Generate Augmented PDF or "Signature Pages"](https://github.com/sul-dlss/heracles-etd/wiki/Generate-augmented-PDF-or-SignaturePage)
- [Failure to create augmented PDF](https://github.com/sul-dlss/heracles-etd/wiki/Failure-to-create-augmented-PDF)
- [Verify blank abstract](https://github.com/sul-dlss/heracles-etd/wiki/Blank-Abstract-Error)

## Testing

### Requires Dev Help

- [[Registrar UAT Testing]]

## Data/APIs

- [Data creation and interaction](https://github.com/sul-dlss/heracles-etd/wiki/Data-Creation-and-Interaction) - data received from PeopleSoft
