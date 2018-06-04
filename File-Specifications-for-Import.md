# DRAFT

Files for import into CHO should conform to the following specifications. Each batch of files `collectionID_YYYY-MM-DD` being should be [bagged](https://en.wikipedia.org/wiki/BagIt) with the data directory including all content. These specs apply to all work types and work types do not have file format requirements. 

## File Suffixes

- `_preservation` = preservation master
- `_preservation_redacted` = redacted preservation master
- `_service` = service master, access master
- `_text` = plain text, transcription
- `_access` = access derivative for user download
- `_thumb` = display thumbnail
- `_front` | `_back` = front or back image of physical media originally containing the object

## Example Directory and File Structures

### Simple Work: One-sided photograph
<pre>
|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- objectID/
                |-- objectID_preservation.tif
                |-- objectID_preservation_redacted.tif
                |-- objectID_service.jp2
                |-- objectID_text.txt
                |-- objectID_thumb.jpg
</pre>
### Simple Work: Folder of manuscript materials
<pre>
|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- objectID/
                |-- objectID_service.pdf
                |-- objectID_text.txt
                |-- objectID_thumb.jpg
                |-- objectID_00001_01_preservation.tif
                |-- objectID_00001_01_preservation_redacted.tif
                |-- objectID_00001_02_preservation.tif
                |-- objectID_00002_01_preservation.tif
                |-- objectID_00002_02_preservation.tif
                |-- objectID_00001_01_service.jp2
                |-- objectID_00001_02_service.jp2
                |-- objectID_00002_01_service.jp2
                |-- objectID_00002_02_service.jp2
</pre>
### Simple Work: Two-sided audio recording
<pre>
|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- objectID/
                |-- objectID_00001_preservation.wav
                |-- objectID_00001_front.jpg
                |-- objectID_00002_preservation.wav
                |-- objectID_00002_front.jpg
                |-- objectID_service.flac
                |-- objectID_access.mp3
                |-- objectID_text.txt
                |-- objectID_thumb.jpg
</pre>
### Nested Work: Folder of manuscript materials
<pre>
|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- objectID/
                |-- objectID_service.pdf
                |-- objectID_text.txt
                |-- objectID_thumb.jpg
                    |-- objectID_00001/
                        |-- objectID_00001_01_preservation.tif
                        |-- objectID_00001_01_preservation_redacted.tif
                        |-- objectID_00001_02_preservation.tif
                        |-- objectID_00001_01_service.jp2
                        |-- objectID_00001_02_service.jp2
                        |-- objectID_00001_thumb.jpg
                    |-- objectID_00002/
                        |-- objectID_00002_01_preservation.tif
                        |-- objectID_00002_02_preservation.tif
                        |-- objectID_00002_01_service.jp2
                        |-- objectID_00002_02_service.jp2
                        |-- objectID_00002_thumb.jpg
</pre>
### Nested Work: Two-sided audio recording
<pre>
|-- choStaging/
    |-- collectionID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- objectID/
                |-- objectID_service.flac
                |-- objectID_access.mp3
                |-- objectID_text.txt
                |-- objectID_thumb.jpg
                |-- objectID_00001/
                    |-- objectID_00001_preservation.wav
                    |-- objectID_00001_service.flac
                    |-- objectID_00001_front.jpg
                    |-- objectID_00001_back.jpg
                |-- objectID_00002/
                    |-- objectID_00002_preservation.wav
                    |-- objectID_00002_service.flac
                    |-- objectID_00002_front.jpg
</pre>

## Example CSV for Import Showing Nested Works
| work_type | object_type  | member_of_collection_ids             | member_of_work_ids                           | identifier                                         | title                            |
|-----------|--------------|--------------------------------------|----------------------------------------------|----------------------------------------------------|----------------------------------|
| generic   | simple       | 74b40138-e7c7-4fd7-badd-264fea1e8aac |                                              | pstsc_01822_99bd77a5e9a492515d6f57cf77940f3e       | Sample Work with File 1          |
| document  | nested       | 74b40138-e7c7-4fd7-badd-264fea1e8aac |                                              | pstsc_01822_32c8aedb60e56da18178f3620443fc92       | Sample Nested Work               |
| document  | nested_child | 74b40138-e7c7-4fd7-badd-264fea1e8aac | pstsc_01822_32c8aedb60e56da18178f3620443fc92 | pstsc_01822_32c8aedb60e56da18178f3620443fc92_00001 | "Sample Nested Work, Sub Work 1 |
| document  | nested_child | 74b40138-e7c7-4fd7-badd-264fea1e8aac | pstsc_01822_32c8aedb60e56da18178f3620443fc92 | pstsc_01822_32c8aedb60e56da18178f3620443fc92_00002 | "Sample Nested Work, Sub Work 2  |

## Notes
- This specification speaks to the import file structure only, files will be organized and stored differently natively in CHO. Persistence to permanent storage may also be organized differently (1.x feature).
- Some examples are modeled as both simple and nested works. The main difference between simple and nested works is in the level of description. Additional metadata can be added to any nested work; if the curator would like to have more than an aggregate desription. nested works are needed.
- The collection directory may or only include a thumbnail or may be omitted.

## Dev Notes
- `_service` and `_thumb` files are included here for reference. In MVP, they will always be pre-supplied and never generated. In CHO 1.x, they will be generated *if not present* during import. (If present during import, use supplied files and do not generate.)
  - When generating `_service` files, always use `_redacted`, if present.
- The checksum provided in manifest-md5.txt should be used confirm fixity once the files are imported to CHO and saved in the technical metadata.
  - MD5 is okay to check fixity for file transfer, but not long-term storage. After ingest, all files should have an SHA-256 checksum generated and saved in the technical metadata for use in ongoing fixity processes. (1.x feature)
- A staging directory is on Isilon, connected via SMB (mapped network drive, connect to server) to upload files. CHO will mount the same directory (NFS) to read the files for import. After a user has completed the import process in the CHO GUI, the files will be deleted from the staging directory.
- If the universal viewer is capable of rendering the files, it should use `_service` files and generate downloadable derivatives on the fly for image-based work types (1.x feature). Audio and moving image work types will come pre-supplied with an access derivative for user download.
- Ordering is a 1.x feature, until then, all works should be sorted by filename.