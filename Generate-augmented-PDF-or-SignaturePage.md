This wiki assumes comfort with the rails console.

## Find your submission

```
submission = Submission.find_by(dissertation_id:) # or Submission.find_by(druid:)
```

## Generate a new augmented PDF and get the path

Note: this is example output, your path will be different.
```
augmented_file_path = SignaturePageService.call(submission:)
=> "/var/folders/ld/b_hg3g4563z0l7njfj07j8ww0000gp/T/submission-1-20250916-49221-qigtvg-augmented.pdf"
```

## Get a filename for the augmented PDF based on the dissertation file

```
augmented_filename = submission.dissertation_file.blob.filename.to_s.sub(/\.pdf\z/, '-augmented.pdf')
```

## Attach the new augmented file to the submission

```
submission.augmented_dissertation_file.attach(io: File.open(augmented_file_path), filename: augmented_filename)
```

## Verify the attachment

And go back to https://github.com/sul-dlss/heracles-etd/wiki/Verify-augmented-pdf

```
heracles-etd(prod)> submission.augmented_dissertation_file.blob
=> 
#<ActiveStorage::Blob:0x000000015ecb99e0
 id: 25,
 key: "rtlxf1jw48kqwuvtr2xna38m6stf",
 filename: "dissertation_gc000wz0001-augmented.pdf",
 content_type: "application/pdf",
 metadata: {"identified" => true, "analyzed" => true},
 service_name: "local",
 byte_size: 15156,
 checksum: "FB5ilLpaS2zsUlETCzJIKQ==",
 created_at: "2025-09-16 17:21:44.645859000 -0700">
heracles-etd(dev)> ActiveStorage::Blob.service.path_for(submission.augmented_dissertation_file.blob.key)
=> "[Settings.file_uploads_root]/rt/lx/rtlxf1jw48kqwuvtr2xna38m6stf"
```
