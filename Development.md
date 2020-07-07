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

## Building and running the REST API

The Nandina REST API (nandina-api) is in the `api` project/folder. It is dependent on other sibling projects, such as `nandina-query` and `nandina-core`. Common IDE's will automatically detect the maven structure and build dependencies in the correct order.

### IntelliJ

To debug/run the API using IntelliJ, create a build configuration that runs as a `Spring Boot` application:
* Main class: `com.lantanagroup.nandina.NandinaApp`
* VM Options: `-Dserver.port=8081 -Dconfig.resource=config-local.json`
   * config.resource = a resource on the classpath
   * config.file = a path to the resource on the file system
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
cd /project/root
docker build . --tag nandina-api
cd /project/root/web
docker build . --tag nandina-web
```