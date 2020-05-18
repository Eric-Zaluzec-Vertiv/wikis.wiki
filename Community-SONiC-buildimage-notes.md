### Build notes ###
- Tested on ubuntu 16 hsv-red build machine
- Setting platform type to broadcom installs files for all devices using broadcom in image. When building custom eSONiC, to save disk space; it would be best to only install device specific platform files. 
- Prereq:
```
    docker
    sudo apt-get install -y python-pip
    sudo python2 -m pip install -U pip==9.0.3
    sudo pip install --force-reinstall --upgrade jinja2>=2.10
    sudo pip install j2cli
    sudo gpasswd -a ${USER} docker
    *relog ssh session
```

- Quick start:
```
    git clone https://github.com/Azure/sonic-buildimage.git
    sudo modprobe overlay
    cd sonic-buildimage
    make init
    make configure PLATFORM=[ASIC_VENDOR]
    *platforms are one of the following names of dirs from https://github.com/Azure/sonic-buildimage/tree/master/platform
    *if running make configure on new platform, the old platform is still used, need to update sonic-buildimg/.platform file with correct platform name  
    make all
```

- Adding device files to image:
`https://github.com/Azure/SONiC/wiki/Porting-Guide#device-specific-files`
installer.conf console & kernel command lines
port_config.ini file maps SONiC port names & ASIC lanes.
Example:
```
    Device files here:
    https://github.com/Azure/sonic-buildimage/tree/master/device/accton/x86_64-accton_as4630_54pe-r0/plugins

    Found on system:
    ./usr/share/sonic/device/x86_64-accton_as4630_54pe-r0/plugins/eeprom.py
```

- `make configure PLATFORM=broadcom` output:
```
	Successfully built c32dfcf434a2
	Successfully tagged sonic-slave-buster-ezaluzec:edc9392dd8a
	SONiC Build System

	Build Configuration
	"CONFIGURED_PLATFORM"             : "broadcom"
	"CONFIGURED_ARCH"                 : "amd64"
	"SONIC_CONFIG_PRINT_DEPENDENCIES" : ""
	"SONIC_BUILD_JOBS"                : "1"
	"SONIC_CONFIG_MAKE_JOBS"          : "8"
	"SONIC_USE_DOCKER_BUILDKIT"       : ""
	"USERNAME"                        : "admin"
	"PASSWORD"                        : "YourPaSsWoRd"
	"ENABLE_DHCP_GRAPH_SERVICE"       : ""
	"SHUTDOWN_BGP_ON_START"           : ""
	"INSTALL_KUBERNETES"              : "n"
	"ENABLE_PFCWD_ON_START"           : ""
	"INSTALL_DEBUG_TOOLS"             : ""
	"ROUTING_STACK"                   : "frr"
	"FRR_USER_UID"                    : "300"
	"FRR_USER_GID"                    : "300"
	"ENABLE_SYNCD_RPC"                : ""
	"ENABLE_ORGANIZATION_EXTENSIONS"  : "y"
	"HTTP_PROXY"                      : ""
	"HTTPS_PROXY"                     : ""
	"ENABLE_SYSTEM_TELEMETRY"         : "y"
	"ENABLE_RESTAPI"                  : "n"
	"ENABLE_ZTP"                      : ""
	"SONIC_DEBUGGING_ON"              : ""
	"SONIC_PROFILING_ON"              : ""
	"KERNEL_PROCURE_METHOD"           : "build"
	"BUILD_TIMESTAMP"                 : "20200518.102955"
	"BUILD_LOG_TIMESTAMP"             : "none"
	"BLDENV"                          : "buster"
	"VS_PREPARE_MEM"                  : "yes"
	"ENABLE_SFLOW"                    : "y"
	"ENABLE_NAT"                      : "y"
	"SONIC_DPKG_CACHE_METHOD"         : "none"

	make[1]: Leaving directory '/srv/home/ezaluzec/sonic/sonic-buildimage'
```