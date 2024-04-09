## MkDocs

The documentation is generated using [MkDocs](https://www.mkdocs.org).

    mkdocs.yml                  # The configuration file.
    mkdocs-base.yml             # Base configuration file.
    docs/
        javascripts/            # JS configuration files for extensions.
        language-specification  # The cQASM language specification
        index.md                # The documentation homepage.

In order to build cQASM-spec documentation, run the following command in the root directory:

```shell
mkdocs build
```

You can serve the documentation locally to see, e.g., what the changes will look like in the browser:
```shell
mkdocs serve
```

The docs are hosted on GitHub pages. To deploy the docs run:
```shell
mkdocs gh-deploy
```

The documentation can also be viewed via the provisioned Docker container.

Run the docker container with the following command

```shell
docker compose up -d
```

The documentation can now be viewed at <http://localhost:8106>.
