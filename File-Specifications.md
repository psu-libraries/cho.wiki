See also [File Approaches](File-Approaches) and [Works](Works).

## Import

Files for import into CHO should conform to the following specifications. Each batch of files `batchID_YYYY-MM-DD` should be [bagged](https://en.wikipedia.org/wiki/BagIt) and zipped (uncompressed). These specs apply to all work types and work types do not have file format requirements.

Users will upload a [CSV of metadata](#example-partial-csv-for-import-showing-nested-works) in the GUI to initiate the import. The CSV will include a relative path to a subdirectory of the data directory in the bag. While the typical user will be uploading all the works to the same collection, this process can be used to upload works to multiple collections because the CSV specifies to which collection each work in the bag belongs.

## File Suffixes

- `_preservation` = preservation master
- `_preservation-redacted` = redacted preservation master
- `_service` = service master, access master
- `_text` = plain text version, transcription
- `_access` = access derivative for user download
- `_thumb` = display thumbnail
- `_front` | `_back` = front or back image of physical media originally containing the object

## Example Directory and File Structures

The following are examples of file names and directory structures for what's inside the bag. The bag will be a serialized zip file.

### Simple Work: One-sided photograph

<pre>
|-- choStaging/
    |-- batchID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- workID/
                |-- workID_preservation.tif
                |-- workID_preservation-redacted.tif
                |-- workID_service.jp2
                |-- workID_text.txt
                |-- workID_thumb.jpg
</pre>

### Simple Work: Folder of manuscript materials

<pre>
|-- choStaging/
    |-- batchID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- workID/
                |-- workID_00001_01_preservation.tif
                |-- workID_00001_01_preservation-redacted.tif
                |-- workID_00001_01_service.jp2
                |-- workID_00001_02_preservation.tif
                |-- workID_00001_02_service.jp2
                |-- workID_00002_01_preservation.tif
                |-- workID_00002_01_service.jp2
                |-- workID_00002_02_preservation.tif
                |-- workID_00002_02_service.jp2
                |-- workID_service.pdf
                |-- workID_text.txt
                |-- workID_thumb.jpg
</pre>

### Simple Work: Two-sided audio recording

<pre>
|-- choStaging/
    |-- batchID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- workID/
                |-- workID_00001_preservation.wav
                |-- workID_00001_front.jpg
                |-- workID_00002_preservation.wav
                |-- workID_00002_back.jpg
                |-- workID_service.flac
                |-- workID_access.mp3
                |-- workID_text.txt
                |-- workID_thumb.jpg
</pre>

### Nested Work: Folder of manuscript materials

<pre>
|-- choStaging/
    |-- batchID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- workID/
                |-- workID_00001/
                    |-- workID_00001_01_preservation.tif
                    |-- workID_00001_01_preservation-redacted.tif
                    |-- workID_00001_01_service.jp2
                    |-- workID_00001_01_thumb.jpg
                    |-- workID_00001_02_preservation.tif
                    |-- workID_00001_02_service.jp2
                    |-- workID_00001_02_thumb.jpg
                |-- workID_00002/
                    |-- workID_00002_01_preservation.tif
                    |-- workID_00002_01_service.jp2
                    |-- workID_00002_01_thumb.jpg
                    |-- workID_00002_02_preservation.tif
                    |-- workID_00002_02_service.jp2
                    |-- workID_00002_02_thumb.jpg
                |-- workID_service.pdf
                |-- workID_text.txt
                |-- workID_thumb.jpg
</pre>

### Nested Work: Two-sided audio recording

<pre>
|-- choStaging/
    |-- batchID_YYYY-MM-DD/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- workID/
                |-- workID_00001/
                    |-- workID_00001_front.jpg
                    |-- workID_00001_preservation.wav
                    |-- workID_00001_service.flac
                |-- workID_00002/
                    |-- workID_00002_back.jpg
                    |-- workID_00002_preservation.wav
                    |-- workID_00002_service.flac
                |-- workID_service.flac
                |-- workID_access.mp3
                |-- workID_text.txt
                |-- workID_thumb.jpg
                    
</pre>

## Example Partial CSV for Import Showing Nested Works

| **identifier**                                         | **level**      | **member_of_ids**                                              | **path**                                                                       | **work_type** | **title**                          |
|----------------------------------------------------|------------|------------------------------------------------------------|----------------------------------------------------------------------------|-----------|--------------------------------|
| pstsc_01822_99bd77a5e9a492515d6f57cf77940f3e       | work       | pstsc_01822                                                | batchID_2018-06-28/data/pstsc_01822_99bd77a5e9a492515d6f57cf77940f3e       | generic   | Sample Simple Work             |
| pstsc_01822_32c8aedb60e56da18178f3620443fc92       | work       | pstsc_01822                                                | batchID_2018-06-28/data/pstsc_01822_32c8aedb60e56da18178f3620443fc92       | document  | Sample Nested Work             |
| pstsc_01822_32c8aedb60e56da18178f3620443fc92_00001 | child_work | pstsc_01822&#124;pstsc_01822_32c8aedb60e56da18178f3620443fc92 | batchID_2018-06-28/data/pstsc_01822_32c8aedb60e56da18178f3620443fc92_00001 | document  | Sample Nested Work, Sub Work 1 |
| pstsc_01822_32c8aedb60e56da18178f3620443fc92_00002 | child_work | pstsc_01822&#124;pstsc_01822_32c8aedb60e56da18178f3620443fc92 | batchID_2018-06-28/data/pstsc_01822_32c8aedb60e56da18178f3620443fc92_00002 | document  | Sample Nested Work, Sub Work 2 |


## Notes

- This specification speaks to the import file structure only, files will be organized and stored differently natively in CHO. Persistence to permanent storage may also be organized differently (1.x feature).
- Some examples are modeled as both simple and nested works. The main difference between simple and nested works is in the level of description. Additional metadata can be added to any nested work; if the curator would like to have more than an aggregate desription. nested works are needed.

## Dev Notes

- `_service` and `_thumb` files are included here for reference. In MVP, they will always be pre-supplied and never generated. In CHO 1.x, they will be generated *if not present* during import. (If present during import, use supplied files and do not generate.)
  - When generating `_service` files, always use `_redacted`, if present.
- The checksum provided in manifest-md5.txt should be used confirm fixity once the files are imported to CHO and saved in the technical metadata.
  - MD5 is okay to check fixity for file transfer, but not long-term storage. After ingest, all files should have an SHA-256 checksum generated and saved in the technical metadata for use in ongoing fixity processes. (1.x feature)
- A staging directory is on Isilon, connected via SMB (mapped network drive, connect to server) to upload files. CHO will mount the same directory (NFS) to read the files for import. After a user has completed the import process in the CHO GUI, the files will be deleted from the staging directory.
- If the universal viewer is capable of rendering the files, it should use `_service` files and generate downloadable derivatives on the fly for image-based work types (1.x feature). Audio and moving image work types will come pre-supplied with an access derivative for user download.