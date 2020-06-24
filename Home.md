<h1>
<strong>
Welcome to the rms-documentation-service!
</strong>
</h1>

# Notes
Please note that at the time of writing this, the most up-to-date 
development branch is pre-dev. This may be changed to the dev branch
by the time our application is passed on to the next batch.
```
To deploy this application locally, you will need to first boot:
   config-service
   discovery-service
   gateway-service
   **as well as any service that has swagger configured that you wish to
   view documentation on. e.g:
        campus-service
        employee-service
        etc...
using mvn spring-boot:run.

Instructions for booting the rms-documentation-service using Git Bash:
   git clone <this repository>
   cd rms-documentation-service
   To run:
      mvn spring-boot:run
```
# Documentation
To configure the rms-documentation-service to recognize any additional
services that are created in the future, you will need a Swagger config class. Samples of these can be found in rms-employee-service and rms-campus-service


**Created: 6/19/2020** <br>
**Updated 6/24/2020**