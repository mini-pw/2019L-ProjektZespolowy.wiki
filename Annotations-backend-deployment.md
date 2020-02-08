# Annotations backend deployment

## Hardware requirements

The application itself is mostly a thin Java-based REST API and can be installed on a very small machine. Only x86-based setups were tested, but it is likely to run on any popular CPU architecture.

## Software requirements

To be able to run the backend, the OpenJDK 8 must be installed on the server as well as the nginx web server.

To be able to build the project package, it is also helpful to have Maven installed (but it is not necessary, there are also other methods to create the jar file).

## Installation

To setup the annotations backend:
1. Make sure that nginx, OpenJDK 8 and Maven are installed on the system.
2. Git clone the main code repository to your machine:
`$ git clone https://github.com/mini-pw/2019L-ProjektZespolowy`
3. Change the working directory to the annotations_be directory:
`$ cd 2019L-ProjektZespolowy/annotations_be`
4. First, build the jar file from sources. To do this, go to the annotations directory. There use the Maven command to package the necessary files.
`$ mvn package`
Then in the target directory 
`annotations/annotations-rest/target/annotations-rest-{version}.jar`
the package will be created.  The properties file can be found in
`annotations/annotations-rest/target/classes/application.properties`.
5. To update the running copy of the package, copy the new jar file into `annotations_be`. Do the same for the `application.properties` (if it was changed).
6. Restart the services.
`# systemctl restart annotations_be`
`# systemctl restart nginx`

## Configuration

The configuration of nginx can be found in the `/etc/nginx/nginx.conf` file on the server. The most important part are these lines of the file:

```
location /api/annotations {
proxy_pass http://localhost:8081;
proxy_redirect     off;
proxy_set_header   Host              $host;
proxy_set_header  X-Real-IP         $remote_addr;
proxy_set_header  X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header  X-Forwarded-Proto $scheme;
}
```

It informs the server that the `localhost:8081` address should be proxied to the location `/api/annotations`.

Another important configuration file is one of the service – annotations_be.service which is to be found in `/etc/systemd/system/annotations_be.service`. There, in `ExecStart`, is the information about what service should be started, then its location and the location of `application.properties`.

```
[Unit]
Description=Annotations BE
After=network.target
StartLimitIntervalSec=0
 
[Service]
Type=simple
Restart=always
RestartSec=1
User=jenkins
ExecStart=/usr/lib/jvm/java-8-openjdk/bin/java -jar /annotations_be/annotations.jar --spring.config.location=file:///annotations_be/application.properties >
 
[Install]
WantedBy=multi-user.target
```

The configuration of the project can be set in the `application.properties` file in the `/annotations/annotations-rest/src/main/resources` directory. There one can change the port on which the app will be served, as well as many other settings.

`server.port=8081`