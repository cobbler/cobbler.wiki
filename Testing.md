## Developing and testing inside a container

We have created an interactive Docker container. This is the preferred way of testing since our CI uses the same container, too.

### Setting up the container

1. Build the container in the repository root with

   `docker build -f docker/develop/develop.dockerfile -t cobbler-dev .`

2. Run the container with

   `docker run -it --rm --name cobbler-dev -v $PWD:/code cobbler-dev`

3. Inside the container, setup everything with

   `./docker/develop/scripts/setup-supervisor.sh`

### During development

To apply any changes, build Cobbler again and restart the `cobblerd` service:

   `make install && supervisorctl restart cobblerd`

In case you want to clean the environment without removing and restarting the container:

   `./docker/develop/scripts/clean-cobbler.sh && supervisorctl restart cobblerd`  

If you get the error message `rm: cannot remove '/var/lib/cobbler/collections/**/*.json': No such file or directory`, you may ignore it since you have no persisted changes.

### Info

> One specific test (`test_get_file_device_path`) will fail, if your host distribution uses Btrfs as filesystem.

## Testing locally

Before running tests, ensure you have installed `requirements-tests.txt` via e.g. pip.

To run tests:

  - Ensure you have pytest installed.
  - Ensure you have a running Cobbler instance which is setup correctly.
  - From within the `tests` directory execute `pytest` if you want to run all tests or execute `pytest xx_test.py` if you want to run tests on one specific file.


_Note that these tests require modifications to a running Cobbler server. They
will attempt to clean up any test objects created, but it may be best to not
execute these on a production Cobbler server._

> Some of the tests will fail outside the docker container due to their specific customization to this container. One specific test will fail, if your host distribution uses Btrfs as filesystem.

## System Tests

Thanks to [@heroin-moose](https://github.com/heroin-moose) we have now a second testsuite which focuses purely on integration-testing Cobbler. This can be executed in the following way:

```
./docker/rpms/build-and-install-rpms.sh --with-system-tests el8 docker/rpms/CentOS_8/CentOS8.dockerfile
```

All files for this testsuite currently live in `<REPO>/system-tests/`. The testsuite is written in pure Bash.

New patterns may be added but consider the following:

- `basic-*`: the usual operations like create, remove, configuration etc. 
- `autoinstall-*`: is special because it require A LOT of time to complete so it shall not be in the default suite.
- `import-*`: is special because when we'll have a few dozens of listing it will be kinda slow too.

## Help

Currently the tests are getting better but we are not yet satisfied with the state of them. There are bugs which could have been prevented by a better testsuite. Thus we welcome any idea and contribution for testsuite improvements!
