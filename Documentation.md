## MkDocs

The documentation, _i.e._, the cQASM language specification, is generated using [MkDocs](https://www.mkdocs.org).

    mkdocs.yml                  # The configuration file.
    mkdocs-base.yml             # Base configuration file.
    docs/
        javascripts/            # JS configuration files for extensions.
        language-specification  # The cQASM language specification
        index.md                # The documentation homepage.

We use [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), a documentation framework on top of MkDocs.

In order to build the documentation, run the following command in the root directory

```shell
mkdocs build
```

You can serve the documentation locally at <http://localhost:8000> by running
```shell
mkdocs serve
```

The docs, _i.e._ the cQASM language specification, are hosted through [GitHub pages](https://qutech-delft.github.io/cQASM-spec/). To deploy the docs run
```shell
mkdocs gh-deploy
```
### Using the Docker Container

The documentation can also be viewed via the provisioned Docker container.
Run the docker container with the following command

```shell
docker compose up -d
```

The documentation can now be viewed at <http://localhost:8106>.
