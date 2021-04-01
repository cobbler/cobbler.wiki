## Running in a dedicated environment

Before running tests, ensure you have installed `requirements-tests.txt`.

To run tests:

  - Ensure you have pytest installed.
  - Ensure you have a running Cobbler instance which is setup correctly.
  - From within the `tests` directory execute `pytest` if you want to run all tests.

Note that these tests require modifications to a running Cobbler server. They
will attempt to clean up any test objects created, but it may be best to not
execute these against a production Cobbler server.

## Developing and testing on the side

We have created an interactive Docker container, to use it you need to have the shell with the docker container open. If you close the shell you need to restart the dockercontainer.

1. Build the Docker Container in the repository root with `docker build -f docker/develop/develop.dockerfile -t cobbler-dev .`
2. Run the Docker-Container with `docker run -it --name cobbler-dev -v $PWD:/code cobbler-dev`
3. Now in the container setup supervisor with `./docker/develop/scripts/setup-supervisor.sh`
4. Setup Cobbler with `make install`
4. Start supervisor with `supervisord -c /etc/supervisord.conf`

Now you can start developing how you want. To apply any changes do the following:

1. `make install`
2. `supervisorctl restart cobblerd`

In case you want to clean the environment without removing and restarting the Docker container you may do the following:

1. `./docker/develop/scripts/clean-cobbler.sh`  
   If this gives you the error message `rm: cannot remove '/var/lib/cobbler/collections/**/*.json': No such file or directory`, you may ignore it since you have no persisted changes.
2. `supervisorctl restart cobblerd`

## Running in Docker

1. Build the Docker container in the repository root with `docker build -f docker/testing/testing.dockerfile -t cobbler-testing .`
2. Run the just built Docker container with `docker run -d --name cobbler-testing cobbler-testing`
3. Enter the Docker container with `docker exec -it cobbler-testing /bin/bash`
4. Just enter `pytest` and hit enter.

After executing the command you should grab a mug and wait for the result. Building the image is quite time consuming.

This is a one-shot container. After completing the testsuite you should exit and throw it away.

## Helping

The tests are currently in a very poor state and we only fixed the most critical integration tests to ensure that
cobbler is running and the api is not broken.