<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary><h2 style="display: inline-block">Table of Contents</h2></summary>
  <ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#project-repository">Project Repository</a></li>
    <li><a href="#build-process">Build Process</a></li>
    <li><a href="#deployment">Deployment</a></li>
    <li><a href="#launching">Launching</a></li>
    <li><a href="#testing-of-functions">Testing of Functions</a></li>
    <li><a href="#foobar">Foobar</a></li>
  </ol>
</details>


<!-- INTRODUCTION -->
## Introduction


<!-- PROJECT REPOSITORY -->
.. code::
.
|-- ContentStore
|   |-- de-DE
|   |   |-- art.mshc
|   |   |-- artnoloc.mshc
|   |   |-- clientserver.mshc
|   |   |-- noarm.mshc
|   |   |-- resources.mshc
|   |   `-- windowsclient.mshc
|   `-- en-US
|       |-- art.mshc
|       |-- artnoloc.mshc
|       |-- clientserver.mshc
|       |-- noarm.mshc
|       |-- resources.mshc
|       `-- windowsclient.mshc
`-- IndexStore
    |-- de-DE
    |   |-- art.mshi
    |   |-- artnoloc.mshi
    |   |-- clientserver.mshi
    |   |-- noarm.mshi
    |   |-- resources.mshi
    |   `-- windowsclient.mshi
    `-- en-US
        |-- art.mshi
        |-- artnoloc.mshi
        |-- clientserver.mshi
        |-- noarm.mshi
        |-- resources.mshi
        `-- windowsclient.mshi
<!-- BUILD PROCESS -->
## Build Process


<!-- DEPLOYMENT -->
## Deployment
### Prerequisites
Docker is used to isolate each service (i.e. mysql database, springboot application)
that we are working on and to be able to develop across different environments.

1. [Install Docker](https://docs.docker.com/get-docker/)
2. Start Docker on your machine

### Launch development container

1. Open terminal and ```cd``` in root directory
2. Run command ```docker compose up```

By executing the last command, docker will create the following containers.
* Container "database" is based on an image of a mysql:8 
* Container "service" is based on an image of openjdk:11
* Container "webserver" is based on an image of nginx

### Extending the service
To be able to deploy your changes to the service you need to fire a build command within your IDE.

To fire a build command in Intellij press ```command``` + ```F9``` on Mac or from ```Menu Build``` --> ```Build Project```

The build command causes the springboot to restart within the container and apply your changes.




<!-- LAUNCHING -->
## Launching


<!-- TESTING OF FUNCTIONS -->
## Testing of Functions


<!-- FOOBAR -->
## Foobar