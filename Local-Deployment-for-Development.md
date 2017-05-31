# Grab the code from the nmdp-bioinformatics Github page

Pre-requisites:
* Java JDK7 or 8
* Git
* Apache Maven

Clone the repository
```
git clone https://github.com/nmdp-bioinformatics/service-epitope.git
```

## Build the project
```
cd service-epitope
mvn clean install
```

## Run the service
```
java -jar dropwizard/target/epitope-dropwizard-0.0.2-SNAPSHOT.jar server dropwizard/src/main/resources/internal.yml
```

The service will then be accessible at [http://localhost:48080/](http://localhost:48080/)
