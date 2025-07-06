# Overview
1. Build an arm64 OCI container using yocto & kas, the [app-container](https://git.yoctoproject.org/meta-virtualization/tree/recipes-demo/images/app-container.bb) demo flask app provided by `meta-virtualization` specifically
2. Provision OCI image to local registry from USB drive using [skopos](https://github.com/unitexe/skopos)
3. Run using podman
4. Test using curl

# Build
## Activate python virtual environment
```bash
source ~/.venv.yocto/bin/activate
```

## Configure kas environment
Configure the build, work, sstate and download directories based on the distro, machine and release. Update paths accordingly.
```bash
export KAS_CONTAINER_ENGINE=podman
export KAS_BUILD_DIR="/media/data/dev/yocto/unit/build/whinlatter/pokyless/arm64-container/"
export KAS_WORK_DIR=$KAS_BUILD_DIR
export SSTATE_DIR="/media/data/dev/yocto/unit/build/whinlatter/sstate/"
export DL_DIR="/media/data/dev/yocto/unit/dl"
```

Build the OCI image.
```bash
kas-container build images/pokyless/arm64-container/app-container/whinlatter.yml
```

# Provision
## Prepare USB after build
Position at root of build directory.
```bash
cd $KAS_BUILD_DIR
```

Copy OCI archive to USB.
Replace USB drive name accordingly.
```bash
cp -f tmp/deploy/images/arm64-container/app-container-latest-oci.tar /media/$(whomai)/USB\ DISK/
```

## Provision OCI archive to local registry from USB
Run the [grpcurl](https://github.com/fullstorydev/grpcurl) commands below from a host on same network as unit device in the root of [skopos](https://github.com/unitexe/skopos) source directory. Update IP address accordingly.

List USB devices.
```bash
grpcurl -plaintext -import-path ./proto -proto ormos.proto -d '{}' '10.0.0.43:50052' unit.containers.v0.Ormos.ListUsbDevices
```

Mount given USB.
```bash
grpcurl -plaintext -import-path ./proto -proto ormos.proto -d '{"device_path": "/dev/sda1", "mount_point": "/mnt/usb"}' '10.0.0.43:50052' unit.containers.v0.Ormos.MountUsbDevice
```

Inspect OCI archive on USB drive for sanity.
```bash
grpcurl -plaintext -import-path ./proto -proto ormos.proto -d '{"file_path": "/mnt/usb/app-container-latest-oci.tar"}' '10.0.0.43:50052' unit.containers.v0.Ormos.InspectImageArchive | jq 'if .isSuccess then .stdout | fromjson else . end'
```

Load OCI archive from USB into local registry
```bash
grpcurl -plaintext -import-path ./proto -proto ormos.proto -d '{"file_path": "/mnt/usb/app-container-latest-oci.tar", "image_name": "app-container", "image_tag": "latest"}' '10.0.0.43:50052' unit.containers.v0.Ormos.LoadImageArchive
```

Umount USB device.
```bash
grpcurl -plaintext -import-path ./proto -proto ormos.proto -d '{"mount_point": "/mnt/usb"}' '10.0.0.43:50052' unit.containers.v0.Ormos.UnmountUsbDevice
```

# Run
SSH into device and run the following command.
```bash
podman run -d -p 10000:9000 localhost:5000/app-container:latest
```

## Test
Send a get request to the `oe` endpoint, this will output `Hello from OpenEmbedded!`.
```bash
curl http://0.0.0.0:10000/oe/ && echo
```

Send a get request to the `yocto` endpoint, this will output `Hello from Yocto!`.
```bash
curl http://0.0.0.0:10000/yocto/ && echo
```

## Cleanup
Stop container.
```bash
podman stop -l
```

Remove container.
```bash
podman rm -l
```