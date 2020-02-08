# Annotations frontend deployment

## Hardware requirements

The application is not very resource-intensive and can be easily ran on a very small Linux machine. In our setup it was deployed together with annotations backend on the same server.

## Software requirements

To be able to run the frontend, the nginx web server must be installed on the server.

To be able to build the project it is recommended to have npm installed, although it is possible to do it using other tools as well (e.g. yarn).

## Installation

To setup the annotations frontend:
1. Make sure that both nginx and npm are installed on the system.
2. Git clone the main code repository to your machine:
`$ git clone https://github.com/mini-pw/2019L-ProjektZespolowy`
3. Change the working directory to the frontend directory:
`$ cd 2019L-ProjektZespolowy/annotations`
4. If this is the first time building this project, you have to install all required dependencies with npm:
`$ npm install`
5. Build the project. First go to the `/frontend` directory. Then use command:
`$ npm run build`
This will cause npm to build the project in the build directory.
6. Copy the built files to the `/usr/share/nginx/html` directory on the server:
`$ cp –r build/* /usr/share/nginx/html`
7. Restart the web server:
`# systemctl restart nginx`

## Configuration

The configuration of the nginx server is to be found in the `/etc/nginx/nginx.conf` directory on the server. There one can find lines:

```
location / {
try_files $uri /index.html;
root   /usr/share/nginx/html;
index  index.html index.htm;
}
```

It informs the server that files from the `/usr/share/nginx/html` directory should be served in the root location.