Unit tests
===========


to launch unit tests, you can use the php cli you have installed on your system.
Or you can use the docker file provided here.

```bash
# set the php version (supported version for tests: 8.2 to 8.5)
export PHP_VERSION=8.4
# build the container  
./launchtests build

# launch tests
./launchtests tests
```