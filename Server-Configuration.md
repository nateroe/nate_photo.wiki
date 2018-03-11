The server runs on Java 8 (Java EE 7). The app server is Wildfly 11. The data store is Postgresql 10.2 (production data store will be Aurora in AWS).

The Java web app is a JAX-RS service using RESTEasy. It finds its data store through JNDI and uses Hibernate as a JPA provider to access the database.

The build process is Maven. Jenkins handles continuous integration.

# Development Environment

On a local Ubuntu server, I have installed:
* Oracle JDK 1.8.0_161
* PostgreSQL (10.x, latest)
* Wildfly 11.0.0
* EXIFTool 10.10
* Jenkins (latest)
* Maven 3.5.2
* NodeJS 8.9.4
* NPM 5.6.0
* @angular/cli 1.7.2


### Java
Make sure that `java -version` responds with the correct version.

### System
The users `jenkins`, `wildfly`, and my local user belong to the group `deployers`, and this is their primary (write) group.

### Postgres
There is a database `natephotodb` with schema `public`.
There is a database user named `javauser` who has been GRANTed ALL on public. (Hibernate builds our tables when the app starts.)

### Wildfly
Wildfly configuration is in BackEnd/WebApp/conf/dev_standalone.xml
(TBD: Postgres module)

### EXIFTool 
`sudo apt-get install libimage-exiftool-perl`

## Integration and Deployment
These applications are required to build and deploy the app during development.

### Maven
Add to path

### Jenkins
(TBD: ...configure lots of stuff...)

### NodeJS, NPM, Angular
https://www.npmjs.com/package/@angular/cli/tutorial