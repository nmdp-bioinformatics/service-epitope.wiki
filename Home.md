Welcome to the service-epitope wiki!
This service reports on alleles and their associated immunogenicity groups and provides matching functions.


# Build and Run the service

Clone the repository
```
https://github.com/nmdp-bioinformatics/service-epitope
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

The service is accessible at [http://localhost:48080/](http://localhost:48080/)
