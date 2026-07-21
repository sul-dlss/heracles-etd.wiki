Related:
* [ETD Pullback & Takedown Log for ETD Service Manager](https://consul.stanford.edu/spaces/ETD/pages/139463238/ETD+Pullback+Takedown+Log+for+ETD+Service+Manager)
* [ETD Pullback Log for Rochelle Lundy](https://docs.google.com/spreadsheets/d/1B3NbcWZeDrHbc8Kq7CfVRwRTh21S7q83NsjCv3wsDs4/edit?usp=sharing)
* [ETD special remediation requests (pullbacks, troubleshooting, etc.)](https://drive.google.com/drive/folders/194DKfdkNdFR5qYXoPB637oWRe_gs4TIG?usp=sharing) - this is where to maintain documentation re specific ETDs to supplement specific Github tickets 
## Definitions
The terms defined below, “pullback” and “takedown,” were not used uniformly up until 2026. This has resulted in confusion for previously documented pullbacks and takedowns. Going forward (starting in 2026), terms used should adhere to the definitions listed below for clarity.
### Pullback
An ETD pullback typically occurs when a publisher who is working with an author to publish all or part of their ETD requests a pullback. Specifically, what is meant by this is an action to pull back the ETD PDF and any supplemental files -- in the SDR -- from visibility to anyone including those with a SUNet ID, without removing the ETD's catalog record from FOLIO, OCLC or Proquest. The publisher may not use the term “pullback” – they may refer to it as an embargo instead.
### Takedown
An ETD takedown request is typically communicated by Stanford University to the University Registrar. The takedown reason may not be provided, although it is presumed to be plagiarism or other fraudulent activity related to the student’s degree or dissertation. What is meant by a takedown is the actions taken to permanently remove the ETD PDF, any supplemental files, and the catalog record from the SDR, OCLC Worldcat, and Proquest if present.
## Process
### Pullback
* The author typically files a ServiceNow ticket which is routed to the Registrar, stating they have a publisher that doesn’t want their ETD to be made available to the public due to forthcoming publication of all or part of their ETD (including anyone with a SUNet ID, if their ETD is currently embargoed).
* If a pullback request comes in via another channel (e.g., sdr-contact), the requester should be directed to file a ServiceNow ticket by choosing "Student Services & Academics" > "Contact Us" on the [ServiceNow page](https://stanford.service-now.com/) or by going directly to the [Student Services contact page](https://stanford.service-now.com/student_services?id=contact_student_services) to open a ticket.
* The Registrar then directs the author to obtain a letter requesting the pullback from the publisher.
Once the publisher letter is received from the author, the Registrar forwards the request and publisher letter to the Stanford Libraries ETD service manager. 
* The ETD service manager forwards the request to the Stanford Libraries Director of Scholarly Communications for review and approval.
Once approved, the ETD service manager takes the following actions to insure only the ETD metadata record appears in SearchWorks and OCLC Worldcat going forward:
  * In Argo, changes the ETD PDF and any supplemental files to citation only, and unshelves all files.
  * Note 1: If the ETD is embargoed, the embargo must expire in order for it to be removed. An easy way to proceed is to set the embargo to expire the next day with "new" rights that are also citation-only.
  * Note 2: an outstanding issue is that the ETD record in SearchWorks will still display with a flag indicating the item is available online. SearchWorks feedback has been filed for this issue which can hopefully be addressed in a future SearchWorks work cycle.

<img width="884" height="445" alt="Screenshot 2026-05-19 at 4 38 28 PM" src="https://github.com/user-attachments/assets/532eb8ae-cb8b-4a69-a4ae-596f2f0330e8" />

***

<img width="884" height="445" alt="Screenshot 2026-05-19 at 4 38 46 PM" src="https://github.com/user-attachments/assets/ee7ae4f3-b3ce-476d-9f46-e51b04d43635" />



* If the ETD was not embargoed at the time of the request, this means the ETD is in Proquest already, or being processed for listing in the Proquest Dissertation DB. In order to “pull back” the ETD from Proquest, a ticket must be filed to request an indefinite embargo. This ensures that only the ETD metadata will appear in the Proquest Dissertation DB going forward. Proquest does not charge a fee for an indefinite embargo request.
  * The ETD service manager sends the indefinite embargo request with justification  to Proquest at: [disspub@proquest.com](mailto:disspub@proquest.com), which automatically creates a ticket in the Proquest system.
* Once the above actions are complete, the ETD service manager notifies the Registrar, and files a [heracles etd git ticket](https://github.com/sul-dlss/heracles-etd/issues) to document the actions taken.
### Takedown
* The Registrar is notified by the university that an ETD takedown is ordered.
* The Registrar notifies the Stanford Libraries ETD service manager of the takedown request.
* The SDR service manager decommissions the item and creates a DOI tombstone page, following the instructions on the [Purging, expunging, and decommissioning page](https://consul.stanford.edu/spaces/SDRdocs/pages/159746145/Purging+decommissioning+and+expunging). 
* The SDR service manager then follows the instructions on the [Expunge content from the SDR page](https://consul.stanford.edu/spaces/SDRdocs/pages/158250360/Expunge+content+from+SDR).
* To have the record purged from OCLC, the ETD service manager should contact the Head of the Data & E-resources Control unit (currently Jeanette Kalchik) to remove the information from FOLIO, since they cannot delete instance records at this time. The same person will also be responsible to contact OCLC to have the record deleted; they will also verify that no other libraries have copy cataloged the record from OCLC and should reach out to those libraries to ask them to remove the record as well.
* If the ETD was not embargoed at the time of the request, this means the ETD is in Proquest already, or being processed for listing in the Proquest Dissertation DB. In order to takedown the ETD from Proquest, a ticket must be filed to request permanent removal.
* The ETD service manager sends the ETD removal request with justification to Proquest at: [disspub@proquest.com](mailto:disspub@proquest.com), which automatically creates a ticket in the Proquest system.
  * Once the above actions are complete, the ETD service manager notifies the Registrar, and files a [heracles etd git ticket](https://github.com/sul-dlss/heracles-etd/issues) to document the actions taken.
* NOTE: As confirmed by both the Registrar (Ron Racilis) and the SUL Director, Office of Scholarly Communications (Rochelle Lundy) in May 2026, there is no responsibility on Stanford or SUL to notify an author who may have cited a dissertation that was taken down.