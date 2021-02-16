## Override API Config

All configurable properties are in `config.json`. To override the configurable properties without touching the original `config.json` file:

Copy the `config.json` file and rename to `config-local.json`. Make customizations to the `config-local.json` file and tell your deployed installation of nandina-api where to find the customized config file.

Since @Autowired Environments will not be loaded you will need to set a VM option such as `-Dconfig=config-local.json` or whatever you named your local config file. This VM option is read in the `JsonPropertySourceFactory.java` file.

In source code, `config.json` is in `api/src/main/resources`. In a maven-compiled WAR file, it is in `WEB-INF/classes`. In the docker image, it is placed in the WAR placed in `/usr/local/tomcat/webapps/ROOT.war`, which gets extracted after the docker image is started in a container.

## Override UI Config

All configuration properties are in the `config.json` file.

When the UI launches it looks for `assets/config.json` and then `assets/local.json`, and merges the two of them together; you don't have to re-specify all of the config parameters in `local.json` if they aren't different from `config.json`.

## Server

| Property | Type | Description |
| -------- | ---- | ----------- |
| fhirServerQueryBase | string | The base URL of the FHIR server used to query data when not connected via smart-on-fhir. |
| fhirServerStoreBase | string | The base url of the FHIR server to use for storing data, such as audit logs. |
| fhirServerQueryAuth| object | |
| authJwksUrl| string | The full URL to the authentication provider's JWKS to validate authentication tokens when passed from the UI to the server. |
| fhirServerQueryAuth | object | |
| &nbsp;&nbsp;mode | string | Either "user-bearer-token" or "basic" or "token" or "oauth2" |
| &nbsp;&nbsp;username | string | The username for mode "token" or the client id used for mode "oauth2" |
| &nbsp;&nbsp;password | string | The password for mode "token" or the secret used for mode "oauth2" |
| &nbsp;&nbsp;tokenUrl | string | The url to request a new token when mode is "oauth2" |
| &nbsp;&nbsp;token | string | The pre-defined token used when mode is "token" |
| prepareQuery | string | The class to use/execute prior to running any of the other query classes. |
| formQuery | string | |
| defaultField | Key/Value | |
| &nbsp;&nbsp;facilityId | string | |
| &nbsp;summaryCensusId | string | |
| &nbsp;XXXX | string | Other fields that should have a default value (XXX = field id) |

## UI

| Property | Type | Description |
| -------- | ----------- | ---------- |
| apiUrl | string | The public URL of the Nandina API service. |
| oauth | object | |
| &nbsp;&nbsp;&nbsp;issuer | string | |
| &nbsp;&nbsp;&nbsp;clientId | string | |
| &nbsp;&nbsp;&nbsp;scope | string | |
| smart | array<object> | A repeatable set of configurations for smart-on-fhir integrations |
| &nbsp;&nbsp;&nbsp;issuer | string | |
| &nbsp;&nbsp;&nbsp;clientId | string | |
| &nbsp;&nbsp;&nbsp;scope | string | |