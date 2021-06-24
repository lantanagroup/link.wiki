## Override Spring Config

The `api` and `query-api` projects are Spring Boot applications. Spring has native support to override the config for the component.

All configurable properties are in `api.yml`. To override the configurable properties without touching the original `api.yml` file:

Copy the `api.yml` file and rename to `api-local.json`. Make customizations to the `api-local.json` file and tell your deployed installation of `api` or `query-api` where to find the customized config file by specifying either:

* Environment variable `JAVA_OPTS` with a value of `-Dspring.config.location=file:/some/path/to/api-config.yml`
* Environment variable named `SPRING_CONFIG_LOCATION` with a value of `file:/some/path/to/api-config.yml`

On windows system, the value should be in the for of `file:/C:/some/path/to/api-config.yml`.

## UI/Web

All configuration properties are in the `config.json` file.

When the UI launches it looks for `assets/config.json` and then `assets/local.json`, and merges the two of them together; you don't have to re-specify all of the config parameters in `local.json` if they aren't different from `config.json`.

* apiUrl: Where the API component is publicly deployed to
* oauth: A complex object that contains other properties related to authentication
   * issuer: A link to where the identity provider is hosted for authenticating users
   * clientId: The ID of the client application in the identity provider
   * scope: A space-separated list of scopes that is requested for each user

Example:

```json
{
  "apiUrl": "http://localhost:8082",
  "oauth": {
    "issuer": "http://some-oauth.com/auth/realms/NHSNLink",
    "clientId": "nhsnlink-app",
    "scope": "openid profile email"
  }
}
```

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
  # CORS configuration used for browser interaction with the API
  cors:
    allowed-origins: '*'
    allowed-headers: '*'
    allowed-credentials: true
    allowed-methods:
      - GET
      - POST
      - PUT
      - OPTIONS
  # List of measures supported by the system
  measures:
      # The internal ID of the measure
    - id: 
      # The URL of where the measure definition is stored
      url: 
      # The name/display of the measure for the UI
      name: 
  # Location information to be included in all reports
  measure-location:
    system:
    value:
    latitude:
    longitude:
  query:
    # "Local" or "Remote"
    # If Local, executes the query from the API directly. Assumes the API has access to the fhir server being queried.
    mode: Local
query:
  # The FHIR server to query
  fhir-server-base: 
  # The class to use to authenticate queries to the FHIR server
  query-auth:
```

Alternative config for "Remote" query mode in the API config:

```yml
  query:
    mode: Remote
    # The location of where the `query-api` is hosted (ex: https://some-location.com)
    url:
    # The API key to send in the form of `Authorization: key <api-key>` when making requests to the `query-api`
    api-key: 
```

### Auth Methods

#### Cerner

Example:

```yml
query:
  fhir-server-base: https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d
  auth-class: com.lantanagroup.link.query.auth.CernerAuth
  auth:
    cerner:
      client-id: 
      secret: 
      scopes: system/AllergyIntolerance.read system/Condition.read system/Observation.read system/Encounter.read system/Patient.read system/MedicationRequest.read system/Procedure.read
      token-url: https://authorization.cerner.com/tenants/ec2458f2-1e24-41c8-b71b-0e701af7583d/protocols/oauth2/profiles/smart-v1/token
```

#### Epic

Example: 

```yml
query:
  fhir-server-base: https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4
  auth-class: com.lantanagroup.link.query.auth.EpicAuth
  auth:
    epic:
      # The private key you used to register your application with Epic-on-FHIR. The value of this property should be a PK8 representation of the key, without the BEGIN and END tags.
      key: 
      clientId: 
      tokenUrl: https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token
      audience: https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token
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
  # The class to use to authenticate fhir server queries, the same as above for the API component
  auth-class:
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