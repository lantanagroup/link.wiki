## Tomcat

### REST API

1. Open `target/nhsnlink-api.war` in an archive tool such as 7zip and make make customizations the config in the `WEB-INF/classes/config.json` file as needed for your environment.
2. Copy `target/nhsnlink-api.war` to the tomcat `webapps` directory.

### UI

3. Setup a static directory for a web app in Tomcat that contains the `web/dist` files. Modify `web/dist/local.json` with customizations for various authentication providers and to tell the UI where to point API requests to. The customized `local.json` file should point to the public url that you setup the `nhsnlink-api.war` module. 

## Docker

To run the docker image:

```
docker run -d -v /some/config-local.json:/nhsnlink.json -e JAVA_OPTS=-Dconfig=/nhsnlink.json nhsnlink-api
docker run -d -v /some/config.json:/usr/share/nginx/html/assets/local.json nhsnlink-web
```