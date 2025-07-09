# OCI Cheat Sheet

# Podman
Run a container that just prints and exits, from local registry.
```bash
podman run --rm localhost:5000/rust-hello-world:latest
```

Run a daemonized container that binds a port and a volume, from local registry.
```bash
podman run -d -p 50059:50051 -v /root/.wg:/root/.wg localhost:5000/unitsrv:latest
```

# Skopeo
Copy OCI tar to local registry.
```bash
skopeo copy oci-archive:container-image-rust-hello-world-latest-oci.tar docker://localhost:5000/rust-hello-world:latest
```

# Umoci
Extract OCI image and examine its contents.
```bash
mkdir container-image-rust-hello-world-latest-oci
tar -xvf container-image-rust-hello-world-latest-oci.tar -C container-image-rust-hello-world-latest-oci
umoci unpack --image container-image-rust-hello-world-latest-oci:latest bundle

ls -al bundle/rootfs/
tree bundle/rootfs/
du -sh bundle/rootfs/*
find bundle/rootfs/ -type f -exec ls -lh {} \; | sort -k5 -hr
```