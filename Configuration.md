## Override Spring Config

The `api` and `query-api` projects are Spring Boot applications. Spring has native support to override the config for the component.

All configurable properties are in `api.yml`. To override the configurable properties without touching the original `api.yml` file:

Copy the `api.yml` file and rename to `api-local.json`. Make customizations to the `api-local.json` file and tell your deployed installation of `api` or `query-api` where to find the customized config file by specifying either:

* Environment variable `JAVA_OPTS` with a value of `-Dspring.config.location=file:/some/path/to/api-config.yml`
* Environment variable named `SPRING_CONFIG_LOCATION` with a value of `file:/some/path/to/api-config.yml`

On windows system, the value should be in the for of `file:/C:/some/path/to/api-config.yml`.

## Override UI Config

All configuration properties are in the `config.json` file.

When the UI launches it looks for `assets/config.json` and then `assets/local.json`, and merges the two of them together; you don't have to re-specify all of the config parameters in `local.json` if they aren't different from `config.json`.

## API

```yml
api:
  # URL where the FHIR server is that is used for storage
  fhir-server-store:
  # URL used to retrieve certs from identity provider to verify that JWT's are valid
  auth-jwks-url: 
  # The class used to download reports
  downloader: com.lantanagroup.nandina.api.download.MeasureReportDownloader
  # The class used to send reports
  sender: com.lantanagroup.nandina.api.download.MeasureReportSender
  # The URL to send reports to
  send-url:
  # List of measures supported by the system
  measures:
      # The internal ID of the measure
    - id: 
      # The URL of where the measure definition is stored
      url: 
      # The name/display of the measure for the UI
      name: 
  query:
    # "Local" or "Remote".
    # If Local, executes the query from the API directly. Assumes the API has access to the fhir server being queried.
    mode: Local
    fhir-server-base: https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d
    query-auth:
      auth-mode: OAuth2
      username: 317986e4-e608-4d1c-9b84-da6146790730
      password: VStlal_dOB3LDEgG93wx0ZEPDURZWamD
      scopes: system/AllergyIntolerance.read system/Condition.read system/Observation.read system/Encounter.read system/Patient.read system/MedicationRequest.read system/Procedure.read
      token-url: https://authorization.cerner.com/tenants/ec2458f2-1e24-41c8-b71b-0e701af7583d/protocols/oauth2/profiles/smart-v1/token
```

Alternative config for "Remote" query mode:

```yml
  query:
    # The URL of the FHIR server being queried
    fhir-server-base: 
    # Authentication information to be used when querying the FHIR server
    query-auth:
      # "None" or "Basic" or "Token" or "OAuth2"
      auth-mode: OAuth2
      # The username or client id to use with "Basic" and "OAuth2" modes respectively
      username: 
      # The password or secret to use with "Basic" and "OAuth2" modes respectively
      password: 
      # The scopes to request for OAuth2 mode
      scopes: 
      # The URL to make the token request from with client id, password and scopes
      token-url: 
```

Alternative config for "Token" query auth mode:

```yml
    query-auth:
      # "None" or "Basic" or "Token" or "OAuth2"
      auth-mode: Token
      # The token to send as "Authorization: Bearer <token>" when querying the FHIR server
      token: 
```

## Query-API

The `query-api` component can have its own configuration when running independently (Remotely) from the API:

```yml
query:
  # The FHIR server to execute queries on
  fhir-server-base: 
  # An API Key that must be present in requests in the form of `Authorization: key <api-key>`
  api-key: 
  # Whitelist of IPs/hosts that are allowed to execute queries
  allowed-remote:
    - 127.0.0.1
  # Authentication to use with the FHIR server being queried. Same as `API` component.
  query-auth:
    auth-mode: OAuth2
    username: 
    password: 
    scopes: 
    token-url: 
```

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