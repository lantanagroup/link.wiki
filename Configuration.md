## Override Spring Config

The `api` and `query-api` projects are Spring Boot applications. Spring has native support to override the config for the component.

All configurable properties are in `api.yml`. To override the configurable properties without touching the original `api.yml` file:

Copy the `api.yml` file and rename to `api-local.json`. Make customizations to the `api-local.json` file and tell your deployed installation of `api` or `query-api` where to find the customized config file by specifying either:

* Environment variable `JAVA_OPTS` with a value of `-Dspring.config.location=file:/some/path/to/api-config.yml`
* Environment variable named `SPRING_CONFIG_LOCATION` with a value of `file:/some/path/to/api-config.yml`

On windows system, the value should be in the form of `file:/C:/some/path/to/api-config.yml`.

## UI/Web

All configuration properties are in the `config.json` file.

When the UI launches it looks for `assets/config.json` and then `assets/local.json`, and merges the two of them together; you don't have to re-specify all of the config parameters in `local.json` if they aren't different from `config.json`.

* apiUrl: Where the API component is publicly deployed to. Make sure this URL matches the environment it is deployed to as it can effect security validation.
* getHelpUrl: A URL where you can link to for help/service desk resources.
* oauth: A complex object that contains other properties related to authentication
   * issuer: A link to where the identity provider is hosted for authenticating users
   * clientId: The ID of the client application in the identity provider
   * scope: A space-separated list of scopes that is requested for each user

Example config.json:

```json
{
  "getHelpUrl": "https://servicedeskURL/servicedesk/portal",
  "apiUrl": "http://localhost:8082"
}
```

Example local.json:

```json
{
  "oauth": {   
      "issuer": "https://oauth.issuerURL.com",   
      "clientId": "appname-app",   
      "scope": "openid profile email"   
    } 
}
```

## API

See the [ApiConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/config/api/ApiConfig.html) for a full list/description of supported configuration properties.

```yml
api:
  # URL where the FHIR server is that is used for storage
  fhir-server-store:
  # URL used to retrieve certs from identity provider to verify that JWT's are valid
  auth-jwks-url: 
  # URL of the JWT issuer
  issuer: 
  # The class used to download reports
  downloader: com.lantanagroup.link.nhsn.MeasureReportDownloader
  # The class used to send reports
  sender: com.lantanagroup.link.nhsn.MeasureReportSender
  # The URL to send reports to
  send-url:
  - https://url1
  - https://url2
  # evaluation service
  evaluation-service: https://https://url.com/fhir
  # terminology service
  terminology-service: https://https://url.com/fhir
  # The class used to determine the list of patient ids that should be queried for
  patient-id-resolver: com.lantanagroup.link.nhsn.StoredListProvider
  # The "system" value of identifiers for DocumentReference resources created to index reports generated 
  document-reference-system: urn:ietf:rfc:3986
  # Configuration specific to terminology, such as value sets
  terminology:
    covid-codes-value-set: classpath:2.16.840.1.113762.1.4.1146.1124.xml
    ventilator-codes-value-set: classpath:mechanical-ventilators.xml
    intubation-procedure-codes-value-set: classpath:intubation-procedures.xml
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
  # Configuration for report definitions supported by the system
  report-defs:
    # Number of times to retry getting the report definitions from the specified URLs
    max-retry: 5
    # How long to wait (in milliseconds) between retries
    retry-wait: 5000
    # OPTIONAL: authentication settings, if no authentication is needed do not add this section
    auth:
      # Mode -> Password or Client
      credential-mode: 
      token-url: 
      username: 
      password: 
      client-id: 
      scope: 
    # A list of URLs for each of the report definitions supported by the system
    urls:
    - https://url.com/report-def-1
    - https://url.com/report-def-2
  # Location information to be included in all MeasureReport resources exported/sent from the system
  measure-location:
    system: 
    value:
    latitude:
    longitude:
  query:
    # "Local" or "Remote"
    # If Local, executes the query from the API directly. Assumes the API has access to the fhir server being queried.
    mode: Local
    # concept maps
    concept-maps:
```

```yml
# Sender settings
sender:
  fhir:    
    send-urls:
      - url:
        # Enable gzip compression
        compress: true/false
        auth-config:
          # Password or Client
          credential-mode: 
          token-url: 
          username: 
          password: 
          client-id: 
          scope: 
```

```yml
# See the QueryAPI section below for a more-complete description of the configurable properties in this section
query:
  # The FHIR server to query
  fhir-server-base: https://url.com/fhir
  # patient resource types (ex: Encounter, Condition, Procedure, etc.)
  patient-resource-types:
   - Encounter
   - Observation
  # additional non-patient resource types
  other-resource-types:
   - Location
   - Medication
```

```yml
# See the ConsumerAPI section below for a more-complete description of the configurable properties in this section
consumer: 
  # URL used to retrieve certs from identity provider to verify that JWT's are valid
  auth-jwks-url: 
  # URL of the JWT issuer
  issuer:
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

### Swagger REST API Docs

The application can produce REST documentation using Swagger UI if configured to do so. This is enabled by default, but can be disabled using `springdoc.api-docs.enabled` configuration property.

Swagger UI is currently only available for the `api` service but will be added to the `agent` and `consumer` services in the future.

The follow explains the configurations related to swagger:

```yml
springdoc:
  # Basic scanning setup if the automated generation of the swagger spec was used
  packages-to-scan: com.lantanagroup.link
  packages-to-exclude: org.hl7.fhir, org.hl7.fhir.r4.model
  pre-loading-enabled: true
  show-login-endpoint: true
  api-docs:
    # If enabled is false, swagger UI is not deployed
    enabled: true
    # Location of where the generated swagger specs are exposed
    path: /api-docs
    # Excludes all packages in Link from the generated swagger spec. Remove this to auto-generate the swagger spec again.
    packages-to-exclude: com.lantanagroup.link
  swagger-ui:
    disable-swagger-default-url: true
    enabled: true
    # The location of the swagger spec
    url: /api/docs
    # The path that should be used to access the Swagger UI. Produces a redirect (Location response header) to the correct /api/docs destination for Swagger UI
    path: /api-docs.html
    # Update this in an override config to enable OAuth2 authentication within Swagger UI
    oauth2RedirectUrl: http://localhost:8082/swagger-ui/oauth2-redirect.html

# Custom config used by ApiController (for example) to add security scheme information the response of /api/docs
swagger:
  auth-url: 
  token-url: 
  scope:
    - openid
    - profile
```

### Auth Methods

#### Cerner

See the [CernerAuthConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/query/auth/CernerAuthConfig.html) for a full list/description of supported configuration properties.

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

See the [EpicAuthConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/query/auth/EpicAuthConfig.html) for a full list/description of supported configuration properties.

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

#### Basic

See the [BasicAuthConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/query/auth/BasicAuthConfig.html) for a full list/description of supported configuration properties.

#### Static Token

See the [TokenAuthConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/query/auth/TokenAuthConfig.html) for a full list/description of supported configuration properties.

## Query-API

See the [QueryConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/config/query/QueryConfig.html) for a full list/description of supported configuration properties.

The `query-api` component can have its own configuration when running independently (Remotely) from the API:

```yml
query:
  # The FHIR server to execute queries on
  fhir-server-base: 
  # An API Key that must be present in requests in the form of `Authorization: key <api-key>`
  api-key: 
  # (optional) The host/ip address of the proxy server that will be making requests to the query-api/agent
  proxy-address: 10.0.0.1
  # Whitelist of IPs/hosts that are allowed to execute queries. If proxy-address is also specified, this is compared to the x-forwarded-for or x-real-ip header values passed forward from the proxy server.
  allowed-remote:
    - 127.0.0.1
  # The class to use to authenticate fhir server queries, the same as above for the API component
  auth-class:
```

## Consumer-API

See the [ConsumerConfig Java Docs](https://lantanagroup.github.io/link/com/lantanagroup/link/config/consumer/ConsumerConfig.html) for a full list/description of supported configuration properties.

The `consumer-api` component can have its own configuration when running independently (Remotely) from the API:

```yml
consumer:
   # URL used to retrieve certs from identity provider to verify that JWT's are valid
  auth-jwks-url: 
  # URL of the JWT issuer
  issuer:
```