## Background

In July 2020, the Digital Library Systems and Services - Infrastructure Team commenced a development workcycle on the ETD application. One of the primary goals was to work on decoupling the ETD application from Fedora 3, so that ongoing work on the Stanford Digital Repository (SDR) -- currently running on Fedora 3 -- would not have a negative impact on the ETD application. One decoupling task involved migrating selected data related to the application’s business logic from the SDR to a standalone database associated with the ETD application. To be clear, the objects will still remain in the SDR and be visible via Argo, with the exception of the specific data now being managed by the database instead of Fedora 3 (these data have never been part of the preserved ETD objects in DOR).

NOTE: See [Inconsistencies in ETD Datastreams, July 2020](https://docs.google.com/document/d/1JCTEhLBUCGlitkI-bmUWm5I_ZKVazrFqqJOCIbdRajA/edit?usp=sharing)

## ETD Management UI

The ETD Management UI is the administrative view for the ETD database. It has been configured for ease of use by the ETD Service manager, and it is a key reference used for [troubleshooting](https://github.com/sul-dlss/heracles-etd/wiki/ETD-troubleshooting-guide) and a tool used for [testing](https://github.com/sul-dlss/heracles-etd/wiki/Working-with-an-ETD). 

Any ETD in production can be edited - after the student has submitted it - by the DLSS [workgroup](https://github.com/sul-dlss/heracles-etd/wiki/Workgroup-management) sdr:etds-sul-staff, and **this must be used with caution** for selected actions only, as covered in various wiki pages for different types of remediation actions.

* ETD Management UI - [stage](https://etd-stage.stanford.edu/admin/)
* ETD Management UI - [prod](https://etd.stanford.edu/admin/)

## ETD Management UI Components

<img width="1312" height="575" alt="Screenshot 2025-09-15 at 2 08 04 PM" src="https://github.com/user-attachments/assets/f5e6dad8-5367-4a64-a4d1-85ee7f89912a" />

On the [landing page](https://etd.stanford.edu/admin/), the top toolbar lists the main access points to the ETD data.

* The [landing page](https://etd.stanford.edu/admin/) displays the current progress of ETDs awaiting various stages of processing, with total counts for each category. A link to the Argo workflow grid for ETDs in process is also provided. The most relevant workflows for monitoring and troubleshooting are etdSubmitWF and accessionWF.
* The [quarterly reports page](https://etd.stanford.edu/admin/reports) contains all quarterly reports since the launch of the ETD service in 2009. Detailed documentation for [quarterly reports](https://github.com/sul-dlss/hydra_etd/wiki/Quarterly-reports) is available.
* The [readers page](https://etd.stanford.edu/admin/readers) contains a table listing all ETD readers for ETDs submitted since the ETD service launch in 2009; it is also searchable. This page is used to add readers if needed, as documented [here](https://github.com/sul-dlss/hydra_etd/wiki/Adding-readers-to-an-ETD-submission).
* The [submissions page](https://etd.stanford.edu/admin/submissions) is the place to view a list of and search for any ETD submitted and approved by the Registrar since the launch of the ETD service in 2009.
  * Each ETD has links in the following columns:
    * **Id** links to a display of every field for that particular ETD, as the table display only lists a sub-set of the data available.
      * NOTE: The following hidden link can be used to view the full list of ETDs submitted since the launch of the ETD service in 2009, with all data columns displayed: https://etd.stanford.edu/admin/full_submissions
    * **Druid** links to the ETD in Argo.
    * **Dissertation ID** links to the admin view for the ETD for the ETD application.
    * **Catkey** links to the ETD in SearchWorks.

## Special note about the ETD Management UI and embargo change requests
* DOR is the canonical record for embargo dates. See the heading [Additional follow-on tasks as required](https://github.com/sul-dlss/heracles-etd/wiki/ETD-embargo-change-requests#additional-follow-on-tasks-as-required) on the _ETD embargo change request_ wiki page for more information.

