### Summary ###
This wiki gives information about how to build & install [Vertiv source code within a SONiC build environment](https://github.com/vertiv-it-systems/damascus-home/issues/9). The build environment was tested on an Ubuntu 16 server.

A sonic-buildimage repository with examples can be found [here](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv).
	
#### I. Build directories ####

- **A.** In the sonic-buildimage repository, there are .mk files in the rules directory and rules.mk files in the platform directory. These files are the frontend recipe makefiles which holds the metadata to describe how source code should be built.

- **B.** Directories in the src directory include all of the backend source code and Makefiles to build the source.

- **C.** Directories in the docker directory and in the platform/broadcom directory are the backend container files and Dockerfiles to build docker containers.

- **D.** The vertiv-build directory includes scripts to kick off a build.
    - Steps to build an image for the EdgeCore AS4630 hardware are the following. Note that these steps will change once build process is more refined. 
		```
		$ git clone -b ez-vertiv https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage
		$ cd sonic-buildimage/vertiv-build/
		$ ./prereq-build.sh
		$ ./build-init.sh
		$ ./build-broadcom-platform.sh
		$ ls -al ../target/sonic-broadcom.bin 		
		```
#### II. Build environment files ####

In the sonic-buildimage repository, the rules/config file includes build configuration parameters. For example, this config file defines how many parallel processes can the build environment run on the server.

#### III. Frontend recipe makefile metadata ####

Recipe makefiles require a target group to be defined. A target group is a set of predefined build rules for specific source code type. Target groups include packages to be built with dpkg, with a python setup script, with a standard makefile, to install a local deb file, to copy local files, to install a deb file from web, to copy files from web, as a simple docker image, or as a docker image. The difference between simple docker image and docker image is that a docker image has to reference a sonic docker image to built from while a simple docker image can be any container image to start(i.e. alpine).

#### IV. Adding dpkg source to build environment ####
- **A.** This example covers adding source code to build environment that is to be installed on the target's host system. The target group defined for this source code is to be built/installed using dpkg. The source code uses autotools to build.

- **B.** The backend for this example is under [src/helloworld](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/src/helloworld). Since dpkg will be used to build and install the code, the debian/ directory was required to be populated. This directory was populated using the debmake tool and following a [debmake guide](https://www.debian.org/doc/manuals/debmake-doc/ch08.en.html#autotools-single) for an autotools project.

- **C.** The frontend files (helloworld.mk & helloworld.dep) for this example are under [rules/](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/rules). 

    The helloworld.mk file defines:
    - Adding helloworld to dpkg target group, `SONIC_DPKG_DEBS += $(HELLOWORLD)`
    - The source code path, `$(HELLOWORLD)_SRC_PATH = $(SRC_PATH)/helloworld`
    - The name and version of the deb file,  `HELLOWORLD = helloworld_$(HELLOWORLD_VERSION)_$(CONFIGURED_ARCH).deb`

- **D.** Overall structure of this example in the repository looks like:
```
 sonic-buildimage/
	src/
		helloworld/
		  configure.ac
		  Makefile.am
		  helloAutotools.c
		debian/
		  rules
		  changelog
		  control
		  ...
	rules/
	  helloworld.dep
	  helloworld.mk
```	  

- **E.** Once the build environment is initialized and configured, a user can build their single package for testing by running the command, `make target/debs/buster/helloworld_1.0-1_amd64.deb`

    To clean, run command, `make target/debs/buster/helloworld_1.0-1_amd64.deb-clean`

#### V. Adding simple docker image to build environment ####
This example covers adding a docker container to the build environment that is to be installed on the target's host system. The target group defined for this is a simple docker image. 

- **A.** The backend Dockerfile for this example is under [platform/broadcom/docker-alpine/
](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/platform/broadcom/docker-alpine). 

- **B.** The frontend files (docker-alpine.mk & docker-alpine.dep) for this example are under [platform/broadcom/](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/platform/broadcom). 

- **C.** The docker-alpine.mk file defines:
    - Adding docker-alpine to simple docker image target group, `SONIC_SIMPLE_DOCKER_IMAGES += $(DOCKER_ALPINE)`
    - Container runtime options, `$(DOCKER_ALPINE)_CONTAINER_NAME = alpine-iptables`
     
      `$(DOCKER_ALPINE)_RUN_OPT +=     --net=host --privileged -t`
    - Dockerfile path, `$(DOCKER_ALPINE)_PATH = $(PLATFORM_PATH)/$(DOCKER_ALPINE_STEM)`
    - Container tarball, ` DOCKER_ALPINE = $(DOCKER_ALPINE_STEM).gz`

    The [rules.mk](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/blob/ez-vertiv/platform/broadcom/rules.mk) and [rules.dep](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/blob/ez-vertiv/platform/broadcom/rules.dep) in platform/broadcom/ directory need to be updated to include building docker-alpine. 
    - Example in rules.mk: `include $(PLATFORM_PATH)/docker-alpine.mk`

- **D.** Overall structure of this example in the repository looks like:
```
 sonic-buildimage/
	platform/
		broadcom/
		  rules.mk
		  rules.dep
		  docker-alpine.mk
		  docker-alpine.dep
			docker-alpine/
			  Dockerfile
			  start.sh
```

- **E.** To build: `make target/docker-alpine.gz` 

    To clean: `make target/docker-alpine.gz-clean`
	
#### VI. Adding makefile source to build environment ####
- **A.** This example covers adding source code to build environment that is to be installed on the target's host system. The target group defined for this source code is to be built/installed using standard makefile. The source code uses autotools to build.

- **B.** The backend for this example is under [src/hellomake](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/src/hellomake/helloworld). Since a standard Makefile is used for this project, the top level Makefile can be a script which defines the commands to build the source code. 
    The [Makefile](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/src/hellomake/Makefile) defines the following:
	- Sets TARGET deb file name `MAIN_TARGET = hellomake_$(CONFIGURED_ARCH).deb`.
	- Runs autotool commands and uses the dpkg-deb command to package up the binary output.
	

- **C.** The frontend files (hellomake.mk & hellomake.dep) for this example are under [rules/](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/rules). 

    The hellomake.mk file defines:
    - Adding helloworld to makefile target group, `SONIC_MAKE_DEBS += $(HELLOMAKE)`
    - The source code path, `$(HELLOMAKE)_SRC_PATH = $(SRC_PATH)/hellomake`
    - The name and version of the deb file,  `HELLOMAKE = hellomake_$(CONFIGURED_ARCH).deb`
- **D.** Overall structure of this example in the repository looks like:
```
 sonic-buildimage/
	src/
		hellomake/
		  Makefile
		    helloworld/
		      configure.ac
		      Makefile.am
		      helloAutotools.c
	rules/
	  hellomake.dep
	  hellomake.mk
```	  

#### VII. Other examples ####

- **A.** GO
    - [Frontend](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/rules/sonic-mgmt-framework.mk)
	- [Backend](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/src/sonic-mgmt-framework)

- **B.** Python Deb
	- [Frontend](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/rules/sonic-ledd.mk)
	- [Backend](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/src/sonic-platform-daemons/sonic-ledd)
	
- **C.** Python Standard Makefile
	- [Frontend](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/rules/python-click.mk)
	- [Backend](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/tree/ez-vertiv/src/python-click)

#### VIII. Broadcom ONIE image ####
The [one-image.mk](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/blob/ez-vertiv/platform/broadcom/one-image.mk) file under the sonic-buildimage/platform/broadcom directory is the recipe file that builds the sonic-broadcom.bin image. 

To install an application, built in the sonic-buildimage, with the sonic-broadcom.bin image; add the application's recipe name to `$(SONIC_ONE_IMAGE)_LAZY_INSTALLS`.

[Examples](https://github.com/Eric-Zaluzec-Vertiv/sonic-buildimage/blob/ez-vertiv/platform/broadcom/one-image.mk#L62) from sections IV and VI is as follows. Note that docker images do not need to be added here. 
```
$(SONIC_ONE_IMAGE)_LAZY_INSTALLS += $(HELLOMAKE) \
                                    $(HELLOWORLD)	
```	