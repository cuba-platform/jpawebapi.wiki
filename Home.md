> We recommend using the [REST API Version 2](https://doc.cuba-platform.com/manual-latest/rest_api_v2.html) for new projects. JPA Web API exists for backward compatibility as a replacement of old REST API v1.

The universal JPA Web API of the platform enables loading and saving any entities defined in the application data model by sending simple HTTP requests. This provides easy way to integrate with a wide range of third-party applications – from the JavaScript code executed in the browser to arbitrary systems running on Java, .NET, PHP or any other platform.

Key API features:

- Loading entity instances from the database by identifier or by JPQL query with parameters.
- Saving new and modified instances, deleting instances.
- Obtaining a description of the data model in HTML format.
- Data representation in JSON and XML formats.
- Middleware service calls.
- User authentication.