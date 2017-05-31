# Grab the Code

**Prerequisites:**

* An Integrated Development Environment (IDE) of your choice eg. Netbeans, Eclipse, IntelliJ, Atom, etc.
* Java JDK7 or 8
  * A software development environment for building applications, applets, and components using the java programming language. Required for viewing/modifying the source code in your preferred IDE.
* Apache Maven
  * A java software building and managing tool. https://maven.apache.org/what-is-maven.html
* Git 
  * A Version Control System that allows for developers to collaboratively work on the same code at the same time from their own machines. https://git-scm.com/downloads

**Clone the repository:**   
This command copies all of the files from the service-epitope repository on to your machine and stores them in their own directory.
```
git clone https://github.com/nmdp-bioinformatics/service-epitope.git
```

## Build the project
Maneuver to the directory that was created for you upon issuing the ```git clone``` command. In this case service-epitope.
```
cd service-epitope
```
From there, issue the following command. 
```
# clean: removes previous target directory
# install: builds the service in new target directory
mvn clean install
```

## Run the service
Issue the following command to run the service on your machine.
```
java -jar dropwizard/target/epitope-dropwizard-0.0.2-SNAPSHOT.jar server dropwizard/src/main/resources/internal.yml
```

The service will then be accessible at [http://localhost:48080/](http://localhost:48080/)
