## Overview
This documentation addresses the error that occurs when there is a failure to create the augmented PDF from the submitted PDF. This sometimes occurs after submission, when the ETD PDF file as submitted is not able to be processed by code that inserts the copyright and signature pages, a process we refer to as "augmentation."

## The Problem
Some properties in the PDF file interfere with post-submission ETD processing such that the PDF file cannot be manipulated to automatically insert the copyright and signature pages. HexaPDF performs validation of the PDF when writing, which may raise errors that prevent writing the augmented PDF.

When this occurs, an alert will be sent by Honeybadger - "failure to created augmented PDF."

The PDF can be examined with HexPDF commandline tools:
```
hexapdf info --check JS-Thesis.pdf
WARNING: Validation error for trailer: ID field should always be set (correctable)
WARNING: Validation error for sub-object of object type Annot (7669,0): Required field Rect is not set
File name:          JS-Thesis.pdf
File size:          136380633 bytes
Creator:            pdf-lib (https://github.com/Hopding/pdf-lib)
Producer:           pdf-lib (https://github.com/Hopding/pdf-lib)
CreationDate:       2024-06-05 07:57:14 +0000
ModDate:            2024-06-05 07:57:14 +0000
Pages:              449
Version:            1.7
```

The ETD author and the Registrar's Office staff do not receive any messages indicating that there is a problem. However, if any user – including the designated faculty Final Reader who is queued to visit the app next and access the augmented file – tries to access it, an error message will appear.

## The Resolution

In the past, if we've confirmed the original PDF can be successfully opened in PDF viewers, we have temporarily disabled validation to generate an augmented PDF manually.  However, in June 2025, we added some logic that retries with validation disabled if the original attempt fails.  Said logic also sends a Honeybadger alert indicating fall-through to generation without input PDF validation.  See https://github.com/sul-dlss/heracles-etd/blob/main/app/services/signature_page_service.rb#L47

The alert will look something like: `Error writing augmented PDF for 11529 with validation. Retrying once without validation`

where the ID in the alert is the internal DB primary key for the ETD, not the `dissertation_id` displayed in the URL (which, for the above example ID, would be https://etd.stanford.edu/view/0000011690).

_NOTE:_ there are a number of places where we re-generate the augmented PDF without checking that one already exists (though there are also places where we check and decline to regenerate).  Thus, you will likely see this alert multiple times for a dissertation if you see it at all.  Details in this Slack thread: https://stanfordlib.slack.com/archives/C3X3D811A/p1749100316374969

If you see this alert, you should take a look at the augmented PDF in question, spot checking it against the original PDF.  The augmented PDF should have two signature pages inserted after the first page of the original, making for new pages 2 and 3, with the rest of the pages from the original kept after the signature pages.

You can obtain the original PDF by e.g. `scp`ing or `rsync`ing it from `/opt/app/etd/workspace/` to your laptop.

Step 1: get the dissertation file key from the submission on the server:
```
bin/rails c -e p
submission = Submission.find_by(dissertation_id: '0000012064')
submission.dissertation_file.blob
#<ActiveStorage::Blob:0x00007f82dbe99c50
 id: 2,
 key: "3necl4magnubxbmvcqnz4nafcloc",
 filename: "Marquez PhD Thesis-Submitted.pdf",
 content_type: "application/pdf",
 metadata: {"identified" => true, "analyzed" => true},
 service_name: "local",
 byte_size: 7437019,
 checksum: "DYPtlagdr77S/edX+GcB6g==",
 created_at: "2025-09-18 09:18:20.584142000 -0700">
```

Step 2: SCP the file to your laptop:

```
> scp etd@sul-hydra-etd-prod:/opt/app/etd/workspace/3n/ec/3necl4magnubxbmvcqnz4nafcloc Marquez\ PhD\ Thesis-Submitted.pdf
> hexapdf info --check Marquez\ PhD\ Thesis-Submitted.pdf
File name:          Marquez PhD Thesis-Submitted.pdf
File size:          7437019 bytes
Author:             Andres Marquez
Creator:            Microsoft Word
Producer:           Acrobat PDFMaker 15 for Word
CreationDate:       2025-09-05 10:02:39 -0700
ModDate:            2025-09-05 10:02:39 -0700
Linearized:         yes
Pages:              216
Version:            1.7
```
Note: the filename above, or you can just use work with the file by blob ID, either way works.

If it looks like the automatic retry went awry, and created an augmented PDF that does not meet expectations, you may have to do further debugging.  Some things to try: pinning to an older version of the hexapdf gem, making sure that the app is on the latest hexapdf version, asking the student to correct validation errors detected in the original input PDF, etc.  Probably best to ask for input from the service manager and/or other devs in the `#dlss-etds-dev` channel.

If you do any further manual remediation/generation, _you should also confirm that the resulting augmented PDF is viewable without error, that the signature pages have been inserted as the new 2nd and 3rd pages, and that the rest of the pages match the original_.

Once the augmented PDF has been generated correctly, please refer to the following documentation to diagnose and fix any problems related to the dissertation content being accessioned before the augmented PDF was generated (which can happen if the registrar approves the dissertation before the augmented PDF is fixed): [Fix Augmented PDF and or "Signature Pages"](https://github.com/sul-dlss/heracles-etd/wiki/Generate-augmented-PDF-or-SignaturePage)