This is how to execute the website locally in a docker environment, it is a good way to test the site without the need of a complete development and production environment.



Pre conditions
--------------------------

You need the following.

* An environment for docker and docker-compose.
* An cli environment with PHP and composer.
* The source of an Anax installation.

It is not yet documented how to get up and running in docker without having PHP and composer installed locally.



Docker setup
--------------------------

Go to your source directory and review the setup for docker.

| File | Purpose |
|------|---------|
| `docker-compose.yml` | The configuration file to start up the container. |
| `config/docker/website.conf` | The Apache virtual host configuration file loaded into the container when run. |

Edit the configuration file, to match your own setup, if needed.

The apache log files are written to a directory path that must exist. You can create it like this.

```
make install-cache # Install the needed cache directories
```



Start and stop the docker container
--------------------------

You can start the website using docker-compose.

```
docker-compose up -d website
```

You can now access the website through `http://localhost:8080`.

Use make if you need to clean the Anax cache.

```
make clean-cache
```

Stop the docker container.

```
docker-compose down
```
