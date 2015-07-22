FREME is configured via the file `application.properties`. In the standalone distribution this file is located in `config/application.properties`, in the source code it is located in `src/main/resources/application.properties`. It is a standard spring property file. You can find additional information on this format in the [official spring documentation](http://docs.spring.io/spring-boot/docs/current/reference/html/howto-properties-and-configuration.html).

Here is an example configuration:

```
server.port=8080

multipart.maxFileSize: 2048MB
multipart.maxRequestSize: 2048MB

workspace.location=workspace
```

Each non-empty line contains a configuration option. The first line assigns the value 8080 to configuration option `server.port`.

## List of available configuration options

### server.port

This specifies the port that the FREME API will listen to. By default it is 8080.

### multipart.maxFileSize

This specifies the maximum file size of a file send to the FREME API via a HTTP POST or PUT request. This is the global configuration option. Individual API endpoints may introduce lower values for the upload file size but individual API endpoints cannot introduce a higher file size than `multipart.maxFileSize`.

### multipart.maxRequestSize

This specifies the maximum file size of a HTTP PUT or POST request send to the FREME API. This is the global configuration option. Individual API endpoints may introduce lower values for the maximum request size size but individual API endpoints cannot introduce a higher file size than `multipart.maxRequestSize`.

### workspace.location

FREME maintains a workspace folder that stores resource files. E.g. all user uploaded templates are stored in a file in this folder. `workspace.location` configures the location of this workspace folder. This configuration option must be set. It can be set either as a relative path from the FREME installation directory or as an absolute path.