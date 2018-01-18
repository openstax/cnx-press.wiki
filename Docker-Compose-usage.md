## Basic Docker Compose Usage

For most `docker-compose` related operations you should be able to use the make abstraction layer:

- build the contains: `make build`
- test the codebase: `make test`
- run the service: `make serve`

## Advanced Docker Compose Usage

### Override Settings

See also, [Understanding multiple Compose files](https://docs.docker.com/compose/extends/#understanding-multiple-compose-files).

Here is an example `docker-compose.override.yml` that adds the `bin` directory to the list of mounted volumes in the app:

```yml
version: '2'
services:
  app:
    volumes:
      - ./bin:/app/bin:z
```
