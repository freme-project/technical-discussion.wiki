# Development server
* url: http://api-dev.freme-project.eu
* ip: 178.254.26.119

## Services

| Service        | URL | Comments  |
| ------------- |:------------:| -----:|
| Jenkins      | [click](http://api-dev.freme-project.eu:8082) | login with GitHub credentials. Binds on port 8082 |
| FREME downloadable distributions | [click](http://api-dev.freme-project.eu/freme-distributions/) | password protected |
| Maven repository - Web UI  | [click](http://api-dev.freme-project.eu/nexus)| password protected |
| FREME maven snapshot repository | [click](http://api-dev.freme-project.eu/nexus/content/repositories/snapshots/)  | Credentials same as Maven repository - Web UI |
| FREME maven release repository | [click](http://api-dev.freme-project.eu/nexus/content/repositories/releases/) | Credentials same as Maven repository - Web UI |
| Development Version of API doc| [click](http://api-dev.freme-project.eu/doc) | |
| Broker tests | - | binds on port 8000 |
| FREME dev installation | [click](http://api-dev.freme-project.eu/current) | |

# Live server
* url: http://api.freme-project.eu
* ip: 178.254.26.140

## Services

| Service        | URL           | Comments  |
| ------------- |:-------------:| -----:|
| FREME 0.1 API | http://api.freme-project.eu/0.1 | listens internally on port 8000 |
| FREME 0.1 API doc| http://api.freme-project.eu/doc/0.1 |  |
| FREME 0.2 API | http://api.freme-project.eu/0.2 | listens internally on port 8001 |
| FREME 0.2 API doc| http://api.freme-project.eu/doc/0.2 |  |
# SSH access

We use ssh key authentication to connect to the server via ssh. Please send your **public** ssh key to jan.nehring@dfki.de to get access.