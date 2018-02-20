The server runs Java 8. The app server is Tomcat 9. The data store is Postgresql 10.2.

The Java web app is a JAX-RS service running on CXF. It configures its data store through JNDI and uses Hibernate as a JPA provider to access the database.

The build process is Maven. Jenkins handles continuous integration.