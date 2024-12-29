# Initialize build environment (first time only)
## Create python virtual environment
Use name of your choice.
```bash
python -m venv ~/.venv.yocto
```

## Activate python virtual environment
```bash
source ~/.venv.yocto/bin/activate
```

## Clone kas repository
Clone to directory of your choice.
```bash
cd ~/dev/src && git clone https://github.com/siemens/kas.git
```

## Install kas to python virtual environment
```bash
cd kas && pip3 install .
```

## Verify kas-container command works
```bash
kas-container
```

This should output something like:
```
Usage: kas-container [OPTIONS] { build | shell } [KASOPTIONS] [KASFILE]
       kas-container [OPTIONS] { checkout | dump | lock } [KASOPTIONS] [KASFILE]
       kas-container [OPTIONS] for-all-repos [KASOPTIONS] [KASFILE] COMMAND
       kas-container [OPTIONS] { clean | cleansstate | cleanall } [KASFILE]
       kas-container [OPTIONS] menu [KCONFIG]

Positional arguments:
build			Check out repositories and build target.
checkout		Check out repositories but do not build.
dump			Check out repositories and write flat version
    			of config to stdout.
lock			Create and update kas project lockfiles
shell			Run a shell in the build environment.
for-all-repos		Run specified command in each repository.
clean			Clean build artifacts, keep sstate cache and downloads.
cleansstate		Clean build artifacts and sstate cache, keep downloads.
cleanall		Clean build artifacts, sstate cache and downloads.
menu			Provide configuration menu and trigger configured build.

Optional arguments:
--isar			Use kas-isar container to build Isar image.
--with-loop-dev		Pass a loop device to the container. Only required if
			loop-mounting is used by recipes.
--runtime-args		Additional arguments to pass to the container runtime
			for running the build.
-l, --log-level		Set log level (default=info).
--version		print program version.
--ssh-dir		Directory containing SSH configurations.
			Avoid $HOME/.ssh unless you fully trust the container.
--ssh-agent		Forward ssh-agent socket to the container.
--aws-dir		Directory containing AWScli configuration.
--git-credential-store	File path to the git credential store
--no-proxy-from-env	Do not inherit proxy settings from environment.
--repo-ro		Mount current repository read-only
			(default for build command)
--repo-rw		Mount current repository writeable
			(default for shell command)
-h, --help		Show this help message and exit.

You can force the use of podman over docker using KAS_CONTAINER_ENGINE=podman.
```

## Deactivate environment (optional)
Deactivate envirionment, it is good to go.
```bash
deactivate
```

# Build a QEMU image
This is one example of a build targeting scarthgap release for `poky` distro and `qemuarm64` machine.

## Initialize kas environment
How one configures the environment depends on the image they want to build. Configure the build, work, sstate & download directories according to your needs.

```bash
export KAS_CONTAINER_ENGINE=podman
export KAS_BUILD_DIR="/home/$(whoami)/dev/yocto/unit/build/scarthgap/poky/qemuarm64/"
export KAS_WORK_DIR=$KAS_BUILD_DIR
export SSTATE_DIR="/home/$(whoami)/dev/yocto/unit/build/scarthgap/sstate/"
export DL_DIR="/home/$(whoami)/dev/yocto/unit/dl"
```

If this is the first time building for this particular combination of release/distro/machine then create the `KAS_BUILD_DIR` as it won't get created automatically.
```bash
mkdir -p $KAS_BUILD_DIR
```

## Activate python virtual environment
```bash
source ~/.venv.yocto/bin/activate
```

## Build
```bash
kas-container build ~/dev/src/meta-unit-kas/images/poky/qemuarm64/core-image-base/scarthgap.yml
```
# Run
```bash
kas-container --runtime-args --privileged shell ~/dev/src/meta-unit-kas/images/poky/qemuarm64/core-image-base/scarthgap.yml -c 'runqemu slirp nographic'
```