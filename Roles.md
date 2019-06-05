# CHO User Roles

As described in [#684](https://github.com/psu-libraries/cho/issues/684) on 2019-06-05.

Collection editor(s) and collection submitter(s) are managed via administrative metadata on the collection itself.

- repository manager (repository-wide role)
  - super admin
  - export metadata and objects as bags (for entire collections and individual or groups of resources, including restricted objects)
  - all features below
- metadata manager (repository-wide role)
  - manage all metadata on all collections, including access rights, collection editors and collection submitter roles
  - manage all metadata on all resources
  - manage OAI and other serialization and syndication settings
  - add and update resources via CSV
  - add and delete resources via GUI
  - export metadata (for entire collections and individual resources, including restricted objects)
  - run reports
- collection editor (per-collection role)
  - manage all metadata on the collection, including access rights and collection submitter role
  - manage all metadata on contained resources
  - add and update resources via CSV
  - add and delete resources via GUI
  - export metadata (for entire collection and individual resources, including restricted objects)
  - run reports
- collection submitter (per-collection role)
  - add resources via GUI
  - add resources via CSV