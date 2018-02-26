The server runs on Java 8 (Java EE 7). The app server is Wildfly 11. The data store is Postgresql 10.2 (production data store will be Aurora in AWS).

The Java web app is a JAX-RS service using RESTEasy. It finds its data store through JNDI and uses Hibernate as a JPA provider to access the database.

The build process is Maven. Jenkins handles continuous integration.