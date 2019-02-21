- [Import](#import)
- [Update](#update)
- [Export](#export)
  - [Collection](#export-collection)
  - [Selection](#export-selection)

## Import
Files for import into CHO should conform to the following specifications. Each batch of files should be bagged, zipped (uncompressed), and staged for import. These specs apply to all work types and work types do not have file format requirements.

Users will upload a CSV in the GUI to initiate the import. The CSV will includes the batchID which will be used to construct the path to the files for a given work (e.g. //CHO/choStaging/batchID/data/workID). While the typical user will be uploading all the works to the same collection, this process can be used to upload works to multiple collections because the CSV specifies to which collection each work in the bag belongs.

