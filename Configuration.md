## Server

| Property | Description |
| -------- | ----------- |
| export.format | "xml" or "json" or "csv" |
| | |
| fhirServerQueryBase | The base URL of the FHIR server used to query data when not connected via smart-on-fhir. |
| fhirServerUserName | If basic authentication is required for the FHIR server, the username to authenticate with the FHIR server. |
| fhirServerPassword | If basic authentication is required for the FHIR server, the password to authenticate with the FHIR server. |
| fhirServerBearerToken | If a Bearer token is supported (such as an API key), the token value (without "Bearer " in it) to use to authenticate against the FHIR server. |
| fhirServerStoreBase | The base url of the FHIR server to use for storing data, such as audit logs. |
| | |
| auth.jwksUrl | The full URL to the authentication provider's JWKS to validate authentication tokens. |
| | |
| prepareQuery | The class to use/execute prior to running any of the other query classes. |
| query | |
| query.hospitalized | The class to use for the Hospitalized query. |
| query.hospitalizedAndVentilated | The class to use for the Hospitalized & Ventilated query. |
| query.hospitalOnset | The class to use for the Hospital Onset query. |
| query.edOverflow | The class to use for the ED/Overflow query. |
| query.edOverflowAndVentilated | The class to use for the ED/Overflow and Ventilated query. |
| query.deaths | The class to use for the Deaths query. |
| query.hospitalBeds | ... |
| query.hospitalInpatientBeds | ... |
| query.hospitalInpatientBedOcc | ... |
| query.hospitalIcuBeds | ... |
| query.hospitalIcuBedOcc | ... |
| query.mechanicalVentilators | ... |
| query.mechanicalVentilatorsUsed | ... |
| | |
| terminology.covidCodesValueSet | The comma-separated list of codes that represent COVID-19 for the environment. |
| terminology.ventilatorCodesValueSet | The comma-separated list of codes that represent the ventilation devices for the environment. |
| terminology.intubationProcedureCodesValueSet | |
| | |
| field | |
| field.default | |
| field.default.facilityId | |
| field.default.summaryCensusId | |

## UI