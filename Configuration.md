## Server

| Property | Type | Description |
| -------- | ---- | ----------- |
| exportFormat | string | "xml" or "json" or "csv" |
| fhirServerQueryBase | string | The base URL of the FHIR server used to query data when not connected via smart-on-fhir. |
| fhirServerUserName | string | If basic authentication is required for the FHIR server, the username to authenticate with the FHIR server. |
| fhirServerPassword | string | If basic authentication is required for the FHIR server, the password to authenticate with the FHIR server. |
| fhirServerBearerToken | string | If a Bearer token is supported (such as an API key), the token value (without "Bearer " in it) to use to authenticate against the FHIR server. |
| fhirServerStoreBase | string | The base url of the FHIR server to use for storing data, such as audit logs. |
| auth | object | |
| &nbsp;&nbsp;&nbsp;jwksUrl | string | The full URL to the authentication provider's JWKS to validate authentication tokens. |
| prepareQuery | string | The class to use/execute prior to running any of the other query classes. |
| query | object | |
| &nbsp;&nbsp;&nbsp;hospitalized | string | The class to use for the Hospitalized query. |
| &nbsp;&nbsp;&nbsp;hospitalizedAndVentilated | string | The class to use for the Hospitalized & Ventilated query. |
| &nbsp;&nbsp;&nbsp;hospitalOnset | string | The class to use for the Hospital Onset query. |
| &nbsp;&nbsp;&nbsp;edOverflow | string | The class to use for the ED/Overflow query. |
| &nbsp;&nbsp;&nbsp;edOverflowAndVentilated | string | The class to use for the ED/Overflow and Ventilated query. |
| &nbsp;&nbsp;&nbsp;deaths | string | The class to use for the Deaths query. |
| &nbsp;&nbsp;&nbsp;hospitalBeds | string | ... |
| &nbsp;&nbsp;&nbsp;hospitalInpatientBeds | string | ... |
| &nbsp;&nbsp;&nbsp;hospitalInpatientBedOcc | string | ... |
| &nbsp;&nbsp;&nbsp;hospitalIcuBeds | string | ... |
| &nbsp;&nbsp;&nbsp;hospitalIcuBedOcc | string | ... |
| &nbsp;&nbsp;&nbsp;mechanicalVentilators | string | ... |
| &nbsp;&nbsp;&nbsp;mechanicalVentilatorsUsed | string | ... |
| terminology | object | |
| &nbsp;&nbsp;&nbsp;covidCodesValueSet | string | The comma-separated list of codes that represent COVID-19 for the environment. |
| &nbsp;&nbsp;&nbsp;ventilatorCodesValueSet | string | The comma-separated list of codes that represent the ventilation devices for the environment. |
| &nbsp;&nbsp;&nbsp;intubationProcedureCodesValueSet | string | |
| field | object | |
| field.default | object | |
| field.default.facilityId | string | |
| field.default.summaryCensusId | string | |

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