By default, all CORS requests to the REST API are allowed. To restrict the origins list you can define a global CORS configuration in the Spring configuration file. 

If the JPA Web API is attached to the **portal** module then modify the `portal-dispatcher-spring.xml`. 

If the JPA Web API is included in the **web** module then modify the `web-spring.xml`:

```XML
<mvc:cors>
    <mvc:mapping path="/api/**" 
                 allowed-origins="http://host1, http://host2"/>
</mvc:cors>
```
