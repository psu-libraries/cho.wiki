- These file specifications are an extension of Penn State's [local digital object guidelines](https://git.psu.edu/digipres/documentation/blob/master/digitalObjectGuidelines/guidelines.md).
- These file specifications apply to [batches](Batch) only. CHO will [store files](https://github.com/psu-libraries/cho/issues/690) in a different layout. CHO will organize files differently in [preservation storage](https://github.com/psu-libraries/cho/issues/793)(1.x feature).
- See [dev notes](#dev-notes).

## File Classes / Suffixes
- `_preservation` = preservation master
- `_preservation-redacted` = redacted preservation master
- `_service` = service master
- `_text` = plain text version, transcription
- `_access` = access derivative,  for user download
- `_thumb` = display thumbnail
- `_front` | `_back` = front or back image of physical media originally containing the object
- `_admin` = administrative file

## File Sets
A [file set](https://github.com/psu-libraries/cho/wiki/File-Sets) is a group of files that represent the same things. For example, a TIFF, JP2, JPG, PDF, TXT, and Thumbnail JPG of the same scanned document all comprise one file set. Most works include many file sets.

There are two types of file sets: normal and representative.

**Normal File Set**
- Represents one component of a work (e.g. one page of a book)
- *Requires a `_preservation` or `_service` file to be present*
- Distinguished from other file sets *with incremental segments* appended to the local identifier

**Representative File Set**
- Represents an entire work (e.g. a book)
- *Requires a `_access` file to be present*
- Distinguished from other file sets *with NO incremental segments*

### Simple Work or Nested Work?
Some examples are modeled as both simple and nested works. The main difference between simple and nested works is in the level of description. Nested works can have fuller and richer metadata. 

Simple works can have multiple file sets, each with its own metadata. But, file sets cannot nest, so their descriptions are flat. Complex, hiearchical metadata requires nested works.

- Simple works contain all their file sets in one directory. 
- Nested works contain two or more sub-directories, which include file sets.[SUBJECT TO CHANGE]

## Example Batch File Structures

The following are examples of zipped bags and CSVs of metadata for different kinds of works. 

&#42; Required for work metadata.

&#43; Required for file set metadata.

### Simple Work: One File Set [MVP]
#### E.g. One-Sided Photograph

<pre>
|-- ingest/
    |-- batchID.zip/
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


| **batch_id**&#42; | **alternate_ids**&#42;&#43; | **title**&#42;&#43;       | **work_type**&#42; | **member_of_collection_ids**&#42; |
| ----------------- | --------------------------- | ------------------------- | ------------------ | --------------------------------- |
| batchID           | workID                      | Simple Work, One File Set | Still_Image      | collectionID                      |

### Simple Work: Many File Sets, Documents [MVP]
#### E.g. Folder of Manuscript Materials

<pre>
|-- ingest/
    |-- batchID.zip/
        |-- bag-info.txt
        |-- bagit.txt
        |-- manifest-md5.txt
        |-- tagmanifest-md5.txt
        |-- data/
            |-- workID/
                |-- workID_00001_01_preservation.tif
                |-- workID_00001_01_preservation-redacted.tif
                |-- workID_00001_01_service.jp2
                |-- workID_00001_01_text.txt
                |-- workID_00001_01_thumb.jpg
                |-- workID_00001_02_preservation.tif
                |-- workID_00001_02_service.jp2
                |-- workID_00001_02_text.txt
                |-- workID_00001_02_thumb.jpg
                |-- workID_00002_01_preservation.tif
                |-- workID_00002_01_service.jp2
                |-- workID_00002_01_text.txt
                |-- workID_00002_01_thumb.jpg
                |-- workID_00002_02_preservation.tif
                |-- workID_00002_02_service.jp2
                |-- workID_00002_02_text.txt
                |-- workID_00002_02_thumb.jpg
                |-- workID_access.pdf
                |-- workID_text.txt
                |-- workID_thumb.jpg
</pre>

| **batch_id**&#42; | **alternate_ids**&#42;&#43; | **title**&#42;&#43; | **work_type**&#42; | **member_of_collection_ids**&#42; |
|-------------|-------------------|-------------|---------------|-------------------|
| batchID     | workID            | Simple work 1 | Document     | collectionID      |
|             | workID_00001_01   | Simple work 1, file set 1 |               |                   |
|             | workID_00001_02   | Simple work 1, file set 2 |               |                   |

### Simple Work: Many File Sets, A/V [MVP]
#### E.g. Multi-Sided Audio Recording, Joined for Access

<pre>
|-- ingest/
    |-- batchID/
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

| **batch_id**&#42; | **alternate_ids**&#42;&#43; | **title**&#42;&#43; | **work_type**&#42; | **member_of_collection_ids**&#42; |
|-------------|----------------|-------------|---------------|-------------------|
| batchID     | workID         | Audio recording 1 | Audio        | collectionID      |
|             | workID_00001   | Audio recording 1, cassette 1, side 1 |               |                   |
|             | workID_00002   | Audio recording 1, cassette 1, side 2 |               |                   |

<hr>

### NESTED WORKS ARE NOT PART OF MVP AND THE SPECS BELOW MAY NOT HAVE BEEN UPDATED SINCE INITIAL DRAFTING, WILL NEED UPDATING BEFORE 1.X SPRINTING
### Nested Work: Folder of manuscript materials [1.x]

<pre>
|-- choStaging/
    |-- batchID/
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

| **alternate_ids** | **member_of_collection_ids** | **batch_id** | **work_type** | **title**     |
| ----------------- | ---------------------------- | ------------ | ------------- | ------------- |
| workID            | collectionID                 | batchID      | Document      | Simple Work   |
| workID_00001      | collectionID&#124;workID     | batchID      | Document      | Nested Work 1 |
| workID_00002      | collectionID&#124;workID     | batchID      | Document      | Nested Work 2 |

### Nested Work: Two-sided audio recording [1.x]

<pre>
|-- choStaging/
    |-- batchID/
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

| **alternate_ids** | **member_of_collection_ids** | **batch_id** | **work_type** | **title**     |
| ----------------- | ---------------------------- | ------------ | ------------- | ------------- |
| workID            | collectionID                 | batchID      | Audio         | Simple Work   |
| workID_00001      | collectionID&#124;workID     | batchID      | Audio         | Nested Work 1 |
| workID_00002      | collectionID&#124;workID     | batchID      | Audio         | Nested Work 2 |

## Dev Notes
- `_service` and `_thumb` files are included here for reference. In MVP, they will always be pre-supplied and never generated. In CHO 1.x, they will be generated *if not present* during import. (If present during import, use supplied files and do not generate.)
  - When generating `_service` files, always use `_redacted`, if present.
- The checksum provided in manifest-md5.txt should be used confirm fixity once the files are imported to CHO and saved in the technical metadata.
  - MD5 is okay to check fixity for file transfer, but not long-term storage. After ingest, all files should have an SHA-256 checksum generated and saved in the technical metadata for use in ongoing fixity processes. (1.x feature)
- If the universal viewer is capable of rendering the files, it should use `_service` files and generate downloadable derivatives on the fly for image-based work types (1.x feature). Audio and moving image work types will come pre-supplied with an access derivative for user download.