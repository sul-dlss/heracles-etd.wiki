Users should not be able to save an ETD with a blank abstract, but this sometimes appears to occur, which generates an HB alert like this as a warning: https://app.honeybadger.io/projects/55164/faults/128474364/01KKKRE6AZ8WNNW7BNV44WNTKM

This doesn't mean that an actual error occurred, the HB alert is meant as a notice that something might be amiss.  We have spent time trying to figure how this is happening, because it should not be possible, but it still seems to occur periodically.

If it occurs:

- find the disseration_id in the HB alert - it will be in the URL that triggered the error and also in the HB context
- go to the rails console for ETD prod and check the status of the dissertation to verify if there is an abstract.  you can also verify if it has been submitted to the registrar

e.g.
```
s=Submission.find_by(dissertation_id:'0000012300')
s.abstract
=> "Autonomous vehicles have demonstrated....."
s.submitted_to_registrar
=> "true"
```

If there is an abstract, no remediation action should be needed. If there is no abstract and it has been submitted to the registrar, this might warrant some remediation.

You can also verify these details in the admin interface: https://etd.stanford.edu/admin/submissions

Search by the dissertation id, then click on the id (in the first column of the table) to view the details in the admin interface (including the presence of the abstract, if has been submitted to the registrar, and if it has been approved).  You can also click the druid to see the object in Argo or the dissertation id to see the ETD view.