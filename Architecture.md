## Modules/Directories

| Module/Directory | Description | Dependencies |
| ---------------- | ----------- | ------------ |
| core | A shared module that describes common interfaces uses by the query engine. |
| api | The SpringBoot application which hosts the RESTful API. | core, query |
| query | All built-in Nandina queries are stored in this module. | core |
| query-api | A Spring Boot REST API for the query component, to allow the queries to be executed behind a firewall upon request from `api` | query |
| cli | The command line tool that can be used to execute the PillBox functionality | core, query |
| web | The user interface for Nandina that uses the RESTful API | N/A |

## External Dependencies

TODO: HAPI, SpringBoot, etc.