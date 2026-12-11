Per a Slack conversation between Ron and Emma on 9/8/26, the Office of the Registrar permits changes to Creative Commons license selection post-submission. To accommodate these requests when they come in from the RO:

## 1. Change the selection in the ETD database
Follow the [instructions for editing the production DB](https://github.com/sul-dlss/heracles-etd/wiki/Editing-the-ETD-production-DB). The fields to edit are `CCLICENSE` and `CCLICENSETYPE`. Options are:

| CCLICENSE | CCLICENSETYPE                                        |
| :-------- | :--------------------------------------------------- |
| 0         | no Creative Commons license                          |
| 1         | CC Attribution license                               |
| 2         | CC Attribution Share Alike license                   |
| 3         | CC Attribution No Derivatives license                |
| 4         | CC Attribution Non-Commercial license                |
| 5         | CC Attribution Non-Commercial Share Alike license    |
| 6         | CC Attribution Non-Commercial No Derivatives license |

## 2. Change the selection in Argo/SDR
This is only necessary if the ETD has already been cataloged and accessioned. If it has not been accessioned yet, changing the selection in the ETD database should propagate the change to SDR. Follow the usual Argo procedure for changing the rights information.

## 3. Regenerate the PDF
See [Fix Augmented PDF instructions](https://github.com/sul-dlss/heracles-etd/wiki/Fix-Augmented-PDF-and-or-%22Signature-Pages%22).