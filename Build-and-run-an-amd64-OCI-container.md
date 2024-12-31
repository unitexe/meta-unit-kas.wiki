# Overview
Build and run an amd64 OCI container, the `app-container` flask app provided by `meta-virtualization` specifically.

# Activate python virtual environment
```bash
source ~/.venv.yocto/bin/activate
```

# Configure
Configure the build, work, sstate and download directories based on the distro, machine and release.
```bash
export KAS_CONTAINER_ENGINE=podman
export KAS_BUILD_DIR="/home/$(whoami)/dev/yocto/unit/build/styhead/pokyless/amd64-container/"
export KAS_WORK_DIR=$KAS_BUILD_DIR
export SSTATE_DIR="/home/$(whoami)/dev/yocto/unit/build/styhead/sstate/"
export DL_DIR="/home/$(whoami)/dev/yocto/unit/dl"
```
* Could replace `pokyless` with `rocky` here if we want musl

If this is the first time building for this particular combination of release/distro/machine then create the `KAS_BUILD_DIR` as it won't get created automatically. The sstate and download directories will get automatically created by bitbake.
```bash
mkdir -p $KAS_BUILD_DIR
```

# Build
```bash
kas-container build ~/dev/src/meta-unit-kas/images/pokyless/amd64-container/app-container/scarthgap.yml
```

# Load
Position at root of build directory.
```bash
cd $KAS_BUILD_DIR
```

Load image.
```bash
podman load -i tmp/deploy/images/amd64-container/app-container-latest-oci.tar
```

# Run
```bash
podman run -dt -p 8080:9000/tcp localhost/latest:latest
```

# Test
Send a get request to the `oe` endpoint, this will output `Hello from OpenEmbedded!`.
```bash
curl http://localhost:8080/oe/ && echo
```

Send a get request to the `yocto` endpoint, this will output `Hello from Yocto!`.
```bash
curl http://localhost:8080/yocto/ && echo
```

# Cleanup
Stop container.
```bash
podman stop -l
```

Remove container.
```bash
podman rm -l
```

Remove image.
```bash
podman image rm localhost/latest:latest
```