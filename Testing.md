## Running locally

Before running tests, ensure you have installed `requirements-tests.txt` via e.g. pip.

To run tests:

  - Ensure you have pytest installed.
  - Ensure you have a running Cobbler instance which is setup correctly.
  - From within the `tests` directory execute `pytest` if you want to run all tests.

_Note that these tests require modifications to a running Cobbler server. They
will attempt to clean up any test objects created, but it may be best to not
execute these on a production Cobbler server._

> Some of the tests will fail outside the testing docker container due to their specific customization to this container. One specific test will fail, if your host distribution uses Btrfs as filesystem.

## Running in a Docker container

1. Build the **testing** Docker container in the repository root with `docker build -f docker/testing/testing.dockerfile -t cobbler-testing .`
2. Run the just built container with `docker run -d --rm --name cobbler-testing cobbler-testing`
3. Enter the container with `docker exec -it cobbler-testing /bin/bash`
4. Just enter `pytest` and hit enter.

After executing the command you should grab a mug and wait for the result. Building the image is quite time consuming.

This is a one-shot container. After completing the testsuite you should exit and throw it away.

## Developing and testing inside a Docker container

We have created an interactive Docker container. To use it, you need to have a shell with the Docker container open. If you close the shell you need to reopen the container.

1. Build the **development** Docker container in the repository root with `docker build -f docker/develop/develop.dockerfile -t cobbler-dev .`
2. Run the container with `docker run -it --rm --name cobbler-dev -v $PWD:/code cobbler-dev`
3. In the container setup everything with `./docker/develop/scripts/setup-supervisor.sh`

Now you can start developing. To apply any changes do the following:

1. `make install`
2. `supervisorctl restart cobblerd`

In case you want to clean the environment without removing and restarting the container you may do the following:

1. `./docker/develop/scripts/clean-cobbler.sh`  
   If you get the error message `rm: cannot remove '/var/lib/cobbler/collections/**/*.json': No such file or directory`, you may ignore it since you have no persisted changes.
2. `supervisorctl restart cobblerd`

> Some of the tests will fail outside the testing docker container due to their specific customization to this container. One specific test will fail, if your host distribution uses Btrfs as filesystem.

## Help

The tests are currently in a very poor state and we only fixed the most critical integration tests to ensure that
Cobbler is running and the API is not broken.