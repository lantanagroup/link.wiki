## Building and running Angular/UI app

The Nandina UI (nandina-web) is in the `web` project/folder.

The Angular CLI needs to be installed so that you can run `ng` commands from the command-line:

```
npm install -g @angular/cli
```

After the Angular CLI is installed, you need to run `npm ci` from within the `web` module/directory to install the Node.JS dependencies.
After all Node.JS dependencies have been installed, you can host the UI application by executing `ng serve --port 8080`. The default configuration for the UI tells the UI to look at `http://localhost:8081` for the Nandina REST API. For the UI to function, the Nandina REST API needs to be running, as well.

### IntelliJ

You can use IntelliJ to run/launch the UI by creating a build configuration for `npm` that runs the `start` script.
Note: IntelliJ *can* run/debug multiple build configs at a single time.

## Building and running the API

The Nandina API is in the `api` project/folder. It is dependent on other sibling projects, such as `query` and `core`. Common IDE's will automatically detect the maven structure and build dependencies in the correct order.

It can be configured to execute the query as part of the api, or it can be configured to request the query from the `query-api` component. Both the `api` and `query-api` components are run as spring boot applications. If your environment is configured to run the query locally, then you only need to run the `web` project and the `api` (Spring Boot) projects. But, if you're testing functionality related to executing the query in a remote location, you will need to run the `web`, `api`, and `query-api` projects simultaneously.

### IntelliJ

To debug/run the `api` or `query-api` using IntelliJ, create a build configuration that runs as a `Spring Boot` application:
* Main class: `com.lantanagroup.nandina.api.ApiApplication`
* VM Options: `-Dserver.port=8081`
* Environment Variables: `SPRING_CONFIG_LOCATION=file:<path-to-your-development-config>/api-local.yml`
* Use classpath of module: `api`

## Version Updates

To update the version number for the modules in the project run the following:

```
mvn versions:set -DnewVersion=2.50.1-SNAPSHOT
mvn versions:revert
mvn versions:commit
```

## Docker

```
docker build . --file Dockerfile.api --tag nandina-api
docker build . --file Dockerfile.query-api --tag nandina-query-api
docker build . --file Dockerfile.web --tag nandina-web
```

## Java Docs

Developer document is stored in the `/docs` folder. It is hosted by GitHub Pages at http://lantanagroup.github.io/nandina.

To update the developer documentation:

1. Delete the `/docs` folder
2. Execute `mvn javadoc:aggregate` from the root directory
3. Commit the changes to the `/docs` folder