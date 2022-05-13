## Requirements

### Lombok

This project uses Lombok to reduce the use of simple patterns, like creating getters/setters.

The Maven POM.xml files reference the Lombok dependencies so that Maven can build the project correctly.

To build this project using an IDE, the Lombok IDE extension must be installed. See [this documentation](https://www.baeldung.com/lombok-ide) on how to install the IDE extension.

## Building and running for development

1. Clone this repo locally
2. Open CMD and go to "web" directory, `run npm ci`
3. Sync the Lantana (if available) config folder with your machine using OneDrive or create your own custom config file
4. Create a server build config in IntelliJ
   * Type: Sprint Boot
   * Main class: com.lantanagroup.link.api.ApiApplication
   * Env variables: SPRING_CONFIG_LOCATION = file:/c:/path/to/onedrive/sync/config/application-dev.yml
   * Use classpath of module: "api"
5. Create a client/UI build config in IntelliJ
   * Type: npm
   * Command: run
   * Scripts: start
   * Create a local.json config file in web/src/main/angular/assets/local.json
6. Hit "Debug" on the server build config
7. Hit "Run" on the UI build config
8. Go to http://localhost:8080 in your browser and it should show the app
9. Test logging in

## Docker

```
docker build . --file Dockerfile.api --tag nandina-api
docker build . --file Dockerfile.query-api --tag nandina-query-api
docker build . --file Dockerfile.web --tag nandina-web
```

## Swagger Docs

Swagger docs are created for REST services and live in the component's `src/main/resources` folder as `swagger.yml`.

The `springdoc` module is used to create a UI for the swagger docs within the service. A REST endpoint at (for example) `/api/docs` responds with the `swagger.yml` content, and ammends security context information that is configured for the service. The security context information allows the SwaggerUI to authenticate against an OAuth2 provider and passes the token in requests executed within the swagger UI.

The `springdoc` module includes functionality to automatically generate the swagger specification based on annotations in the java code. This functionality is not used.

The `application.yml` file for the service has swagger config sections to indicate where the swagger spec is located for the UI, and includes information about callback URLs for OAuth2 authentication requests.

See [Configuration - Swagger REST API Docs](https://github.com/lantanagroup/link/wiki/Configuration#swagger-rest-api-docs) for more details

## Java Docs

Developer document is stored in the `/docs` folder. It is hosted by GitHub Pages at http://lantanagroup.github.io/link.

To update the developer documentation:

1. Delete the `/docs` folder
2. Execute `mvn clean install javadoc:aggregate` from the root directory.
   * This will de-lombok the source code and create .java files in each project's target/generated-sources directory that includes getters/setters and their respective comments
   * The maven javadoc plugin is configured in the root POM.xml file to use `target/generated-sources/delombok` for each of the modules to base it's sources on.
3. Commit the changes to the `/docs` folder