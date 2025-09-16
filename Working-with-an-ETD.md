It can be useful to manually edit an ETD in progress, for example, to test uploads (as was needed for this ticket: https://github.com/sul-dlss/hydra_etd/issues/1477)

To do this, you need an non-submitted ETD, and there are likely many of these on QA from partially run integration tests.  You basically need one of these that is set to your SUNETID (so you can edit it).  You can look for one on the admin interface by filtering on "not submitted": https://etd-qa.stanford.edu/admin/submissions?q%5Bregapproval_eq%5D=Not+Submitted&commit=Filter&order=id_desc

You can then further filter by your SUNETID.  If you find one, you can edit it directly by just clicking the dissertation_id link from the admin interface.  If you don't find one, you can steal someone else's and manually set the SUNETID to your own, so you can edit it.  Just copy the dissertation_id and then head to the Rails console:


```
sul-hydra-etd-qa.stanford.edu
bundle exec bin/rails c -e p

submission = Submission.find_by(dissertation_id: 'DISSERTATION_ID')
submission.sunetid = 'YOUR_SUNETID'
submission.save
```

Then you can edit it: https://etd-qa.stanford.edu/submit/DISSERTATION_ID/edit
