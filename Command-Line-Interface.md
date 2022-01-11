## Overview

The `cli` project represents a command line interface for executing common actions for Link.

The command line interface is based on [Spring Shell](https://spring.io/projects/spring-shell).

Install the command line shell by running `mvn install` on the root project. `link-cli.jar` will be created in the `cli/target` directory as a result.

Start the command line shell with the following:

```
java -jar link-cli.jar
```

For some shell commands (i.e. `query`) a configuration needs to be provided. Do so with the following:

```
java -jar link-cli.jar --spring.config.location=file:RELATIVE_LOCATION_OF_CONFIG_FILE.yml
```

The Spring Shell establishes a server bound to port 8080 by default. To override the default port:

```
java -jar link-cli.jar --server.port=XXXX
```

An common example of a command to launch the shell is as follows:

```
java -jar link-cli.jar --server.port=8086 --spring.config.location=file:pilot-site-config.yml
```

In this example, `pilot-site-config.yml` is in the same directory as `link-cli.jar`

## Command: query

The command executes the query class as specified in configuration and bundles the resulting data. The bundle is either printed on the screen, or saved to a file.

| Parameter | Description |
| --------- | ----------- |
| -patient | (Required) The patient to query for (only one at a time). i.e. "Patient/PatientFhirId" or "<system>|<identifier>". Can specify multiple patients by using a comma (,) with no spaces.
| -output | (Optional) A path to store the patient data bundle |

Additional information about what EHR's FHIR server to query for data from is stored in the config file:

**link-cli.yml**

```yaml
query:
  query-class: com.lantanagroup.link.query.uscore.Query
  fhir-server-base: https://ehr-fhir-server/api/FHIR/R4
  auth-class: com.lantanagroup.link.query.auth.EpicAuth
  auth:
    epic:
      key: 'MIIEvQ...'
      tokenUrl: https://oauth-server/oauth2/token
      audience: https://oauth-server/oauth2/token
      clientId: <the-client-id>
  uscore:
    queries:
      - Encounter?patient=Patient/{{patientId}}
      - Condition?category=encounter-diagnosis&patient=Patient/{{patientId}}
      - Condition?category=problem-list-item&patient=Patient/{{patientId}}
      - MedicationRequest?patient=Patient/{{patientId}}
      - Observation?category=laboratory&patient=Patient/{{patientId}}
      - AllergyIntolerance?clinical-status=active&patient=Patient/{{patientId}}
      - Procedure?patient=Patient/{{patientId}}
      - ServiceRequest?patient=Patient/{{patientId}}
      - Coverage?patient=Patient/{{patientId}}
```

Examples:

```
query -patient Patient/SomePatientId -output c:\users\some-user\Downloads\somepatientid.xml
query -patient Patient/SomePatientId1,Patient/SomePatientId2,Patient/SomePatientId3 -output c:\users\some-user\Downloads\somepatientid.xml
query -patient http://some-system|patient-mrn-1,http://some-system|patient-mrn-2 -output c:\users\some-user\Downloads\somepatientid.xml
```

## Command: generate-and-submit

The command executes an HTTP request to an installation of Link to generate a report, and then immediately submits the report.

Parameters for this command are all defined in a custom configuration. For example:

**link-cli.yml**

```yaml
cli:
  generate-and-submit:
    api-url: http://location-of-link-installation.com/api
    period-start: -48
    period-end: -24
    report-type-id: <id-of-report-type-in-link-installation>
    auth:
      token-url: http://oauth/.../token
      user: auth-user
      pass: auth-pass
      scope: Observation.read Patient.read Encounter.read ...
```

Example:

```
generate-and-submit
```