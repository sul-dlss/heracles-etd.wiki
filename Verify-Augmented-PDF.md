This wiki page is intended for someone comfortable using the rails console.

Note that fixing the augmented PDF will also fix the SignaturePages for the preview.

### 1. Check the augmented PDF in the reader view

Someone in the etds-sul-staff workgroup, per the ETD service manager and config/settings.yml for `groups.dlss`, should be able to go to `https://etd.stanford.edu/view/1234567890` where 1234567890 is the 10 digit dissertation id.  If you know the druid, you can visit the Argo page for the druid `https://argo.stanford.edu/view/(yer_druid_here)` and see the dissertation id as a displayed id, next to the catkey.

Anyway, from `https://etd.stanford.edu/view/1234567890` there is a PDF file showing as the dissertation. View this file -- can a pdf viewer open it?  Are the copyright and signature pages there?

### 2. Verify the augmented PDF attachment

Another thing you can check: the actual files. As the files in heracles-etd are stored using ActiveStorage, this is a bit more challenging and requires comfort with the rails console.

With a known the dissertation ID or druid:

#### In the rails console
```
heracles-etd(prod)> dissertation_id = '[THE DISSERTATION ID]' # or druid = '[THE DRUID]'
heracles-etd(prod)> etd = Submission.find_by(dissertation_id:) # Submission.find_by(druid:)
heracles-etd(prod)> etd.augmented_dissertation_file.attached?
  ActiveStorage::Attachment Load (2.7ms)  SELECT "active_storage_attachments".* FROM "active_storage_attachments" WHERE "active_storage_attachments"."record_id" = 1 AND "active_storage_attachments"."record_type" = 'Submission' AND "active_storage_attachments"."name" = 'augmented_dissertation_file' LIMIT 1 /*application='HeraclesEtd'*/
=> true # if this is false - there is no augmented PDF attached to this submission
heracles-etd(prod)> etd.augmented_dissertation_file.blob
  ActiveStorage::Blob Load (2.3ms)  SELECT "active_storage_blobs".* FROM "active_storage_blobs" WHERE "active_storage_blobs"."id" = 11 LIMIT 1 /*application='HeraclesEtd'*/
=> 
#<ActiveStorage::Blob:0x0000000130d31ef0
 id: 11,
 key: "q20zb3qhqp3sp3mqn63qx31wm1xs",
 filename: "dissertation-augmented.pdf",
 content_type: "application/pdf",
 metadata: {"identified" => true, "analyzed" => true},
 service_name: "local",
 byte_size: 14544,
 checksum: "pfdoDhZ1Rz/RKSEPB0CDcA==",
 created_at: "2025-09-16 11:51:12.630127000 -0700">
heracles-etd(dev)> ActiveStorage::Blob.service.path_for(etd.augmented_dissertation_file.blob.key)
=> "[Settings.file_uploads_root]/q2/0z/q20zb3qhqp3sp3mqn63qx31wm1xs"
```
#### On the system shell

Verify filesize and date, and type:
```
ls -l [Settings.file_uploads_root]/q2/0z/q20zb3qhqp3sp3mqn63qx31wm1xs
-rw-r--r--@ 1 amcollie  staff  14544 Sep 16 11:51 [Settings.file_uploads_root]/q2/0z/q20zb3qhqp3sp3mqn63qx31wm1xs

file [Settings.file_uploads_root]/q2/0z/q20zb3qhqp3sp3mqn63qx31wm1xs
[Settings.file_uploads_root]/q2/0z/q20zb3qhqp3sp3mqn63qx31wm1xs: PDF document, version 1.4, 1 pages
```

If any of these steps fail, move onto [[Generate augmented PDF or SignaturePage]]