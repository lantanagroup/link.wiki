## Server

| Property | Type | Description |
| -------- | ---- | ----------- |
| export.format | string | "xml" or "json" or "csv" |
| | | |
| fhirServerQueryBase | string | The base URL of the FHIR server used to query data when not connected via smart-on-fhir. |
| fhirServerUserName | string | If basic authentication is required for the FHIR server, the username to authenticate with the FHIR server. |
| fhirServerPassword | string | If basic authentication is required for the FHIR server, the password to authenticate with the FHIR server. |
| fhirServerBearerToken | string | If a Bearer token is supported (such as an API key), the token value (without "Bearer " in it) to use to authenticate against the FHIR server. |
| fhirServerStoreBase | string | The base url of the FHIR server to use for storing data, such as audit logs. |
| | | |
| auth | object | |
| auth.jwksUrl | string | The full URL to the authentication provider's JWKS to validate authentication tokens. |
| | |
| prepareQuery | string | The class to use/execute prior to running any of the other query classes. |
| query | object | |
| query.hospitalized | string | The class to use for the Hospitalized query. |
| query.hospitalizedAndVentilated | string | The class to use for the Hospitalized & Ventilated query. |
| query.hospitalOnset | string | The class to use for the Hospital Onset query. |
| query.edOverflow | string | The class to use for the ED/Overflow query. |
| query.edOverflowAndVentilated | string | The class to use for the ED/Overflow and Ventilated query. |
| query.deaths | string | The class to use for the Deaths query. |
| query.hospitalBeds | string | ... |
| query.hospitalInpatientBeds | string | ... |
| query.hospitalInpatientBedOcc | string | ... |
| query.hospitalIcuBeds | string | ... |
| query.hospitalIcuBedOcc | string | ... |
| query.mechanicalVentilators | string | ... |
| query.mechanicalVentilatorsUsed | string | ... |
| | | |
| terminology | object | |
| terminology.covidCodesValueSet | string | The comma-separated list of codes that represent COVID-19 for the environment. |
| terminology.ventilatorCodesValueSet | string | The comma-separated list of codes that represent the ventilation devices for the environment. |
| terminology.intubationProcedureCodesValueSet | string | |
| | | |
| field | object | |
| field.default | object | |
| field.default.facilityId | string | |
| field.default.summaryCensusId | string | |

## UI

| Property | Type | Description |
| -------- | ----------- | ---------- |
| apiUrl | string | The public URL of the Nandina API service. |
| | | |
| oauth | object | |
| oauth.issuer | string | |
| oauth.clientId | string | |
| oauth.scope | string | |
| | | |
| smart | array<object> | A repeatable set of configurations for smart-on-fhir integrations |
| smart.issuer | string | |
| smart.clientId | string | |
| smart.scope | string | |