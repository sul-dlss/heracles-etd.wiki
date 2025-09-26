## Context

Do-able by ETD Service Manager.

The need may occasionally arise to add an extra reader or outside reader to an ETD submission, outside of the student submission process. This will typically be requested by the Registrar. This is an easy task to complete using the ETD Management UI.

## Adding a reader to an ETD

Ideally, you will be adding a reader before the Registrar has approved the ETD. If this is not the case and the Registrar has already approved the ETD, after adding the reader you will need to enlist follow-on developer assistance (they would follow [these directions](https://github.com/sul-dlss/heracles-etd/wiki/Fix-Augmented-PDF-and-or-%22Signature-Pages%22-from-Preview)), and you will need to coordinate with the ETD cataloger in SUL to make sure the reader is added to the Folio record.
 
1. The Registrar should supply you with the information needed to fill out the form, with the exception of "Position" which you can figure out yourself by consulting the ETD app admin view (more on that below). 
2. Navigate to the [readers page](https://etd.stanford.edu/admin/readers) in the ETD Management UI.
3. Scroll all the way to the right, and look for the "New Reader" button in the upper right-hand corner of the page. Click on it.
4. Add the new reader by filling out the form as follows:
- Reader Name: Last name, first name
- Prefix - if one is available
- Suffix - if one is available
- SUNet ID - if Stanford staff
- Role - will be one of the following:
![Screenshot 2025-09-26 at 2 45 02 PM](https://github.com/user-attachments/assets/ce74c009-6215-4bc1-965d-fd3a901492fd)
- Final Reader - yes or no 
- Internal/External - int or ext (ie, internal or external to Stanford)
- Position - expressed as a number, this is the numerical order in which this reader will appear on the signature page. The order is alphabetical as follows: Position 1 is always the Final reader, followed by all other _internal_ readers in alphabetical order by last name, followed by any _outside_ readers in alphabetical order by last name. Consult the ETD app admin view to see the list of readers for the ETD.
- Submission (ETD DB ID) - ID without the leading zeroes
- Created at - Do not use. Database updates automatically.
- Last updated at - Do not use. Database updates automatically.
5. Click "Create Reader".
