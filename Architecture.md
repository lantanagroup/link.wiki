## Modules/Directories

| Module/Directory | Description | Dependencies |
| ---------------- | ----------- | ------------ |
| core | A shared module that describes common interfaces uses by the query engine. |
| query | All built-in Nandina queries are stored in this module. | core |
| api | The SpringBoot application which hosts the RESTful API. | core, query |
| cli | The command line tool that can be used to execute the PillBox functionality | core, query |
| web | The user interface for Nandina that uses the RESTful API | REST API |

## External Dependencies

TODO: HAPI, SpringBoot, etc.