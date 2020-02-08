# Gathering module deployment

## Hardware requirements

The central backend can be installed on any reasonably modern x86-based machine. It may be possible to run it on other architectures, but that was not tested. It can easily scale up or down depending on the hardware provided, but at least a dual-core machine with 1 GB of system memory is recommended. Usually the most limiting factor is disk space. According to our rough estimates, the system should be able to store at least 80 000 pages of documents with OCR data in 100 gigabytes.

The OCR function is known to be very resource-intensive, so if the project requires performing OCR on a large number of documents, a bigger, multi-core machine with support for vector operations (AVX) is recommended. Another (temporary) solution is to perform OCR off-site on a different machine and copy the results manually to the production server.

## Software requirements

The backend can be installed on most popular Linux distributions and possibly other Unix-based systems as well. Debian, Ubuntu and Arch Linux have been tested and are known to work.

The only other software required by the system to run is Docker and Docker Compose and Git to download the code from the repository.

## Installation

Installation and deployment of the central (gathering) backend is relatively simple, as most of it is managed automatically by Docker and docker-compose. Docker will automatically setup the central file store, database, API and the background worker queue.
1. Install the Docker Engine: https://docs.docker.com/install/
2. Install Docker Compose: https://docs.docker.com/compose/install/
3. Git clone the main code repository to your machine:
`$ git clone https://github.com/mini-pw/2019L-ProjektZespolowy`
4. Change the working directory to the backend directory:
`$ cd 2019L-ProjektZespolowy/gathering/backend`
5. Build the images and start containers:
`# docker-compose build && docker-compose up –d`
Building of the image can take up to a few minutes depending on your machine’s specification.

## Configuration

The following section assumes the root folder is `gathering/backend`.
- The most important configuration file is `docker-compose.yml`, which holds settings important for the entire deployment, such as mappings to directories on the host machine or the port to listen on (80 by default).
- Web server’s configuration can be found in `nginx/nginx.conf`. It is possible to use the nginx server to setup rudimentary rate or bandwidth limiting, additional SSL/TLS encryption, compression, advanced logging and much more. Please refer to nginx documentation for more information.
- The main entrypoint script for the application is located in `app/entrypoint.sh`. Use it to manipulate some of Django’s command-line settings.
- The main entrypoint script for the Celery worker is located in `app/entrypoint_celery.sh`. It can be used to for example change the number of Celery worker threads. Refer to Celery documentation for more information.
- More Django and Celery-related settings can be found in files located in the `app/config` directory.