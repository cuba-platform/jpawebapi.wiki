To load an object, you should perform GET request `{host:port}/app-portal/api/find.<format>` with the following parameters:

- **e** − the description of the required object in `<entity-id>` or `<entity-id-view>` format (see [EntityLoadInfo](https://doc.cuba-platform.com/manual-latest/link_to_screen.html)). For example, `sales$Order-43c61345-d23c-48fe-ab26-567504072f05-_local`. Thus, the format allows you to specify required view of the loaded object.

- **s** − current session identifier

**format** element of the request specifies the result format. It takes two values: `xml` and `json`.

Example of a request, which returns the result in `xml` format:

```
http://localhost:8080/app-portal/api/find.xml?e=sales$Order-60885987-1b61-4247-94c7-dff348347f93-orderWithCustomer&s=c38f6bf4-fae7-4ee6-a412-9d93ff243f23
```

Example of request, which returns the result in `json` format:

```
http://localhost:8080/app-portal/api/find.json?e=sales$Order-60885987-1b61-4247-94c7-dff348347f93-orderWithCustomer&s=c38f6bf4-fae7-4ee6-a412-9d93ff243f23
```
