## General
  * Descriptive, Administrative, Technical and Preservation metadata can be attached to any object (collection, work, fileset).
    * This includes access controls (rights).
    * In practice, files should rarely, if ever, have descriptive metadata attached. (PCDM does not strictly allow descriptive metadata at the file-level.)
  * A fileset should:
    * include only one preservation file (though preservation_redacted may be included),
    * apart from sufixes, all filenames should match within a fileset (objectID_incrementals), and
    * may include a thumbnail.
  * Filesets can only belong to collection (representative imagery, project documentation) and work objects.
  * Filesets are derived from file and directory names.
  * Files can only belong to filesets.

## Characteristics of Works
  * Simple Works (MVP)
    * A work with one or more child filesets.
      * No nesting.
    * Filesets may be sorted by idenitifer so that they appear in order. [post-cordination]
    * Filesets will not show up in search results, only parent work.
    * Descriptive metadata is attached to the work, *no descriptive metadata on the fileset*.
  * Nested Works (MVP)
    * A work with two or more child filesets, no child works.
      * One level of nesting using filesets only.
    * Filesets may be sorted by identifier so that they appear in order. [post-cordination]
    * Filesets will not show up in search results, only parent work will display.
    * Descriptive metadata is attached to the work and fileset.
  * Nested works (1.X / ? -- Needs stakeholder engagment with content)
    * A work with two or more child works, not child filesets.
      * Many levels of nesting using works.
    * Child works may be sorted by identifier so that they appear in order. [post-cordination]
    * Child works and filesets will not show up in search results, only parent work will display.
    * Descriptive metadata is attached to the work, child works, and filesets.