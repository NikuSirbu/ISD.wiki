REST stands for Representational State Transfer. (It is sometimes spelled "ReST".) It relies on a stateless, client-server, cacheable communications protocol -- and in virtually all cases, the HTTP protocol is used.

REST is an architecture style for designing networked applications. The idea is that a simple HTTP is used to make calls between machines.

Much like Web Services, a REST service is:
* Platform-independent (you don't care if the server is Unix, the client is a Mac, or anything else),
* Language-independent (C# can talk to Java, etc.),
* Standards-based (runs on top of HTTP), and
* Can easily be used in the presence of firewalls.

To implement a REST interface on our server we have used JAX-RS and Jersey :

```JAX-RS:``` Java API for RESTful Web Services (JAX-RS), is a set if APIs to developer REST service. JAX-RS is part of the Java EE6, and make developers to develop REST web application easily.

```Jersey:``` Jersey is the open source, production quality, JAX-RS (JSR 311) Reference Implementation for building RESTful Web services. But, it is also more than the Reference Implementation. Jersey provides an API so that developers may extend Jersey to suit their needs.

Using Maven it is necessary to add the below dependencies :
* asm.jar
* jersey-bundle.jar
* json.jar
* jersey-server.jar

Also the ```web.xml``` should be updated :

```Java
<servlet>
     <servlet-name>Jersey Web Application</servlet-name>
     <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
     <load-on-startup>1</load-on-startup>
</servlet>
     <servlet-mapping>
     <servlet-name>Jersey Web Application</servlet-name>
     <url-pattern>/path</url-pattern>
</servlet-mapping>
```

The next step is to define the class that will handle the GET method :

```Java
@Path("/our_path")
public class Foo {
 
	  @GET
	  @Produces("application/json")
	  public Response someMethod() throws JSONException {
 
		// Do something when the get method is called
 
		String result = "Some message or JSON"
		return Response.status(200).entity(result).build();
	  }
}
```

Reference 
* http://crunchify.com/how-to-build-restful-service-with-java-using-jax-rs-and-jersey/