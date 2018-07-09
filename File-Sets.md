  * Descriptive, Administrative, Technical and Preservation metadata can be attached to any object (collection, work, fileset).
    * This includes access controls (rights).
    * In practice, files should rarely, if ever, have descriptive metadata attached. (PCDM does not strictly allow descriptive metadata at the file-level.)
  * A file set should:
    * include only one preservation file (though preservation_redacted may be included),
    * apart from sufixes, all filenames should match within a file set (workID_incrementals), and
    * may include a thumbnail.
  * File sets can only belong to collection (representative imagery, project documentation) and work objects.
  * File sets are derived from file and directory names.
  * Each collection and work will have a representative file set. This file set will not be designated in its own subdirectory but can be derived from the filenmame which will match the [workID](Identifiers) plus [sufixes](File-Specifications#file-suffixes).
  * Files can only belong to file sets.
  * See also [Works](works).