## Context

**This troubleshooting guide is for the ETD Service Manager.**

In March 2020, work by the DLSS Infrastructure team commenced to decouple the ETD application from Fedora 3, to reduce potential impacts on the application from the SDR evolution underway. However, the bulk of the Infrastructure Team work occurred during the ETD workcycle which started on 13 July (albeit with prep tasks the week prior), and concluded on 25 September.

A cornerstone of the decoupling work was to move selected ETD workflow steps to a database-driven solution. The database solution necessitates a wholly changed approach to Service Manager troubleshooting, which is outlined below.

## What matters and how to fix things

It is important to note the key role that the ETD Service Manager plays in noticing or being informed of errors/issues with ETDs and the ETD application, and the key role they play in facilitating resolution. The Service Manager may be able to perform the remediation themself, or they may need to facilitate resolution by filing a ticket and reaching out to the Infrastructure or Ops Team.

Daily monitoring (under "What to monitor" below) is essential, with an especially attentive eye during the last 2 weeks of each quarterly submission deadline, and the week following the submission deadline.

The [main wiki](https://github.com/sul-dlss/heracles-etd/wiki) for this github repository contains links to many common types of issues along with instructions on how to remediate them.

### Common problems to watch out for

* Requests for embargo extensions from the student author (note 2-year maximum allowed)
* Inability of Registrar or UIT Administrative Systems to access or submit ETDs to the UAT environment
* Registrar request to re-post an ETD
* Any sort of error or issue which is prohibiting:
  * the student from submitting their ETD,
  * the Registrar from approving the ETD,
  * accessioning the ETD in the SDR,
  * cataloging of the ETD 
* NOTE: The above list is not exhaustive.

### What to monitor
* [ETD DB dasboard](https://etd.stanford.edu/admin/url) - keep an eye on ETDs in the various stages of processing. In particular just after the quarterly submission date, make sure that all in process steps display "0" after a few days. The processing queues should clear out unless there is a stuck ETD that requires manual intervention. Watch out for this.
* Honeybadger alerts for heracles-etds
* Emails to Service Manager from Registrar, or occasionally from students directly
* Emails to Service Manager from various SUL staff, for example re cataloging issues
* Emails sent to: sul-dlss-etds@lists.stanford.edu

### Troubleshooting environments
* * [ETD DB dasboard](https://etd.stanford.edu/admin/url) - keep an eye on ETDs in the various stages of processing. In particular just after the quarterly submission date, make sure that all in process steps display "0" after a few days. The processing queues should clear out unless there is a stuck ETD that requires manual intervention. Watch out for this.
* [ETD Management Database](https://etd.stanford.edu/admin/dashboard)
  * The ETD DB administrative dashboard contains a list of all the ETD status/processing steps, along with click-through links for every ETD in each category. This should be relied upon for tracking ETD status. NOTE: In the Aug/Sept 2025 ETD work cycle, the decision was made to retire the ETD workflow grid in Argo and instead rely upon the ETD DB administrative dashboard, which essentially contains the same information.

* ETD application - Admin view
  * By dissertation ID, as in this example: https://etd.stanford.edu/submit/0000008099
  * By ETD druid, as in this example: https://etd.stanford.edu/submit/druid:zx757td6773

### [Key contacts](https://consul.stanford.edu/display/ETD/Key+Staff+and+Roles)