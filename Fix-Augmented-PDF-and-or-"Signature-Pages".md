This wiki page is intended for someone comfortable using the rails console.

If there is a problem creating the augmented PDF, e.g. https://github.com/sul-dlss/hydra_etd/issues/955, here is how to fix it.  There may be multiple steps.

Note that fixing the augmentedPDF will also fix the SignaturePages for the preview.

### 1. Check the Augmented PDF.

[Verify the augmented PDF](https://github.com/sul-dlss/heracles-etd/wiki/Verify-augmented-pdf)

### 2. If the Augmented PDF Needs To Fixed, Correct It

[Generate an augmented PDF](https://github.com/sul-dlss/heracles-etd/wiki/Generate-Augmented-PDF-or-%22Signature-Pages%22)

### 3. If the ETD Is Not Yet Approved By the Registrar, You're Done!

The ETD files are not accessioned until after the Registrar approves, so no problem.  https://etd.stanford.edu/submit/druid:whatever  (or dissertation id) is a way to see this easily.

### 4. If the ETD Has Been Approved By the Registrar and is Accessioned ... More Fun Awaits!

Check in Argo and see if the ETD has been fully accessioned:  `https://argo.stanford.edu/view/(yer_druid_here)`.  If so

1. Open for versioning in Argo (e.g. an Admin version with a comment like "Re-generated augmented PDF.  see \<github issue\>")
2. Perform the following in the rails console

```ruby
# Pull up the Cocina object and lets you confirm it's in an actionable state
druid = 'druid:whatever'
submission = Submission.find_by!(druid: druid)
object_client = Dor::Services::Client.object(druid)  
current_version = object_client.version.current
workflow_status = object_client.version.status.open
# workflow_status should be true. If it isn't, ask ETD and/or SDR service manager for help.

# Follow the directions for creating an augmented PDF and verify the dissertation file and the augmented PDF
```
3. Then start accessioning
```
StartAccessionJob.perform_now(druid)
```

4. (Optional) Verify that the augmented PDF is downloadable from Argo (from preservation and stacks links), and that it's been preserved (you can e.g. run `md5sum` on the file in pres storage)


### 5. If the ETD Has Been Approved By the Registrar and is NOT Yet Accessioned ...

Even more fun times await.  

TBD