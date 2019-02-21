CHO will leverage multiple identifiers. University Libraries has local conventions for semantic identifiers and CHO uses opaque identifiers (valkyrie resource IDs and ARKs). All of these values are stored as an array in the data dictionary identifier field. Semantic identifiers will be leveraged during the import and export process.

Identifiers are closely related to [digital object guidelines](https://git.psu.edu/digipres/documentation/wikis/Digital-Object-Guidelines).

### Local Identifiers

* institutionalID
  * *This isn't actually an object identifier*, but it does form the first section of all other identifiers.
  * Unique code to represent the holding institution. Is often Penn State, but not exclusively. Based is US Marc Organizational codes, this local list is [maintained with digital preservation documentation](https://git.psu.edu/digipres/documentation/wikis/Institutional-Identifiers).
  * e.g. `pstsc` or `pst`.
* collectionID
  * Unique code to represent a library or archival collection.
  * Archival collection identifiers typically contain an institutionalID and a five digit number.
  * Library collection identifiers are often the same as the instituionalID, though if a library has multiple collections, it may contain an additional segment.
  * e.g. `pstsc_01822` or `pstmck`.
* workID
  * Unique code to represent a work.
  * Archival collection works
    * institutionId_collectionId_refID
    * refID refers to a unique identifier for an archival resource in [ArchivesSpace](https://aspace.libraries.psu.edu).
  * Library collection works
    * institutionId_oclcID
      * Additional segments may be added to distinguish between volumes in sets or serials. 
  * e.g. `pstsc_01822_3acd94bbf7fe36d14007bd7a5a8b00d3`, `pstmck_0756930263_1956`, or `pstsc_0026888540`.
* fileSetID
  * Unique code to represent a file set for a page or component of a work.
  * Typically contains a workID with additional segments for page and side, though the segments may be used for other units.
  * e.g. `pstsc_01822_3acd94bbf7fe36d14007bd7a5a8b00d3_00001_001` or `pstmck_0756930263_1956_00001_01`.
* fileID [is this needed? any different than file name?]

### CHO Identifiers

* Valkyrie Resource ID
  * Unique opaque idenitifier assigned by Valkyrie to each object.
  * Used behind the scenes in CHO but not exposed in the UI.
* [ARKs: Archival Resource Key identifier](http://n2t.net/e/ark_ids.html)
  * Unique opaque identifier automatically minted by CHO for every work.
  * International standard for persistent, opaque URIs. Similar to DOIs and can be resolved using n2t.net.
* batchID
  * batchID is a unique identifier for particular set of content being loaded into CHO. Typically, a batch will contain content from a single collection, but this is not required; a batch may contain works from multiple collections. A batch id includes some sort of string or combination of strings and should end with a YYYY-MM-DD date. E.g. `pst_01131_2018-07-25` or `johnsonLB_2018-07-25`.