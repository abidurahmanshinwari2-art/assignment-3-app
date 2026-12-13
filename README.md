# SP22-BCS-108 Notes

Flask notes application for CSC418 Assignment 3.

- Name: Abidurahman shinwari
- Registration: SP22-BCS-108
- Database: MySQL 8
- Application repository: this repository
- Test repository: https://github.com/abidurahmanshinwari2-art/assignment-3-tests

The Jenkins pipeline checks out this repository, clones the test repository, runs the Selenium tests in Docker, then starts the application with `docker-compose.yml`. The web container listens on port 5000 and is published on host port 8082. MySQL listens on port 3306 inside the network and is published on host port 3309.

Leave the compose project stopped until a push triggers the pipeline. The Jenkins job name is assignment-3.
