## Pre Requred
* Install docker
* Install Java8+

## Initialize
### run docker containers
$ document/init/init.sh

### build
$ ./gradlew -Penv=local -x test

## Run
$ java web/web-top/build/lib/