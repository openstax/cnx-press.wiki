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
You can check your results by using `docker-compose config`, which will render the override settings into the original.

### Using the slim dump

More information about the slim dump can be found at [How To: Get a slim database dump](https://github.com/Connexions/devops/wiki/How-To%3A-Get-a-Slim-Database-Dump).

Once you've acquired the slim database dump file, you'll want to mount it in the `db` service. That can be done using `docker-compose.override.yml` as follows:

```yml
version: '2'
services:
  db:
    environment:
      POSTGRES_DB: repository
      POSTGRES_USER: rhaptos_admin
    volumes:
      # slim database dump
      # https://github.com/Connexions/devops/wiki/How-To%3A-Get-a-Slim-Database-Dump
      - ${PWD}/cnx_slim_dump.2018-01-10.4.sql.gz:/docker-entrypoint-initdb.d/y__cnx_slim_dump.sql.gz
```

Note, the `y__cnx_slim_...` in the mounted file name. This ensures the `initdb.sh` script in the cnx-db container is run alphabetically before the dump file.

You'll want to start up the `db` service before other services, because the load does take a little while. You can do that via `docker-compose up db` or (M. Mulich prefers) `docker-compose up -d db && docker-compose logs db`.