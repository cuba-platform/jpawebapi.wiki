To upload a file to [FileStorage](https://doc.cuba-platform.com/manual-latest/file_storage.html), use the `POST` request `{host:port}/app-portal/api/upload` with the following parameters:

- **s** − current session ID.
- **name** - file name
- **ext** - file extension
- **size** - file size in bytes

File is sent in the request body.
