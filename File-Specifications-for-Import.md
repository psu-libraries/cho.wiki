# DRAFT -- CHO SIP Specification (Files) -- DRAFT

Files for ingest into CHO should conform to the following specifications. A staging directory is on Isilon, connect via SMB (mapped network drive, connect to server) to upload files. CHO will mount the same directory (NFS) to read the files for import. After a user has completed the import process in the CHO GUI, the files will be deleted from the staging directory.

Each batch of files (collectionID_YYYY-MM-DD) being imported should be [bagged](https://en.wikipedia.org/wiki/BagIt) with the data directory including all content.

Applies to all work types. All work types can have any file format. If the universal viewer is capable of rendering the files, it should use _service files and generate downloadable derivatives on the fly for image-based work types(1.x feature). Audio and moving image work types will come pre-supplied with an access derivative for user download.

## File Class Suffixes

- _preservation = preservation master
- _preservation_redacted = redacted preservation master
- _service = service master, access master
- _text = plain text transcription
- _access = access derivative for user download
- _thumb = display thumbnail
- _front | _back = front or back image of physical media originally containing the object

## Notes

- import = ingest, upload, stage, batch load
- _service and _thumb files are included here for reference. In MVP, they will always be pre-supplied and never generated. In CHO 1.x, they will be generated *if not present* during import. (If present during import, use supplied files and do not generate.)
  - When generating _service files, always use _redacted, if present.
  - Neither _service or _thumb files should persist to permanent storage.
- This specification speaks to the import file structure only, files will be organized and stored differently natively in CHO. Persistence to permanent storage may also be organized differently.
- Persistence to permanent storage, while mentioned here, is a 1.x feature.
- The checksum provided in manifest-md5.txt should be used confirm fixity once the files are imported to CHO and saved in technical metadata.
  - MD5 is okay to check fixity for file transfer, but not long-term storage. After ingest, all files should have a SHA-256 checksum generated and saved in the technical metadata for use in ongoing fixity processes. (1.x feature)
- collectionID directory may be omitted or only include a thumbnail.
- If no _thumb is included for a moving image or audio work, please use _front.jpg if available.

## Example File Structures

Ignore file extensions, base file classification off the suffix.

### Generic | Document | Still Image | Map

|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- collectionID/
                |-- collectionID_service.pdf
                |-- collectionID_text.txt
                |-- collectionID_thumb.jpg
            |-- objectID/
                |-- objectID_preservation.tif
                |-- objectID__preservation_redacted.tif
                |-- objectID_service.jp2
                |-- objectID_text.jp2
                |-- objectID_thumb.jpg
                |-- objectID_front.jpg

### Moving Image | Audio 

|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- collectionID/
                |-- collectionID_thumb.jpg
            |-- objectID/
                |-- objectID_preservation.wav
                |-- objectID_service.flac
                |-- objectID_access.mp3
                |-- objectID_text.txt
                |-- objectID_thumb.jpg

### Nested Moving Image | Audio

|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- collectionID/
                |-- collectionID_thumb.jpg
            |-- objectID/
                |-- objectID_service.flac
                |-- objectID_access.mp3
                |-- objectID_text.txt
                |-- objectID_thumb.jpg
                |-- objectID_00001/
                    |-- objectID_00001_preservation.wav
                    |-- objectID_00001_service.flac
                    |-- objectID_00001_access.mp4
                    |-- objectID_00001_text.txt
                    |-- objectID_00001_front.jpg
                    |-- objectID_00001_back.jpg
                |-- objectID_00002/
                    |-- objectID_00002_preservation.wav
                    |-- objectID_00002_service.flac
                    |-- objectID_00002_access.mp3
                    |-- objectID_00002_text.txt
                    |-- objectID_00002_front.jpg
                    |-- objectID_00002_front.jpg``