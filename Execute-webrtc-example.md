## Pre Requred
* Install docker
* Install Java8+

## Initialize
### run docker containers
$ document/init/init.sh

### build
$ ./gradlew -Penv=local -x test clean build

## Run
$ java -jar web/web-top/build/libs/app.jar

https://localhost:8443