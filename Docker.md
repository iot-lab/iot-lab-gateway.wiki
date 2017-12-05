In the iot-lab-gateway code we've provided 3 different Dockerfiles, one to run the REST server, one to do unit tests, one to develop support for new custom open nodes.

Included dependencies
=====================

The included Dockerfile includes all the necessary dependencies listed in [Installation](https://github.com/iot-lab/iot-lab-gateway/wiki/Installation)

For all the subsequent `docker` commands, `sudo` might be needed depending on whether your user is in the `docker` group.

REST server docker image
========================

To build the image :

    docker build -t iot-lab-gateway .

To run the REST server inside the docker container:

    ./docker-run

Command line arguments for docker-run:

    usage: docker-run [--help] [-v VOLUME] [-b BOARD_TYPE] [-h HOSTNAME]
                      [-c NODE_TYPE] [-d] [-r]
                      [cmd [cmd ...]]

    positional arguments:
      cmd                   Command to run inside the docker container (default:
                            None)

    optional arguments:
      --help
      -v VOLUME, --volume VOLUME
                            Host directory containing the gateway code, usually gateway_code (default: None)
      -b BOARD_TYPE, --board-type BOARD_TYPE
                            Set node board type (default: m3)
      -h HOSTNAME, --hostname HOSTNAME
                            Set hostname (default: custom-123)
      -c NODE_TYPE, --node_type NODE_TYPE
                            Set control_node_type (default: no)

    options:
      -d, --daemon          Daemon mode
      -r, --reloader        Reloader


You can mount a gateway_code folder into the docker container, so that you can modify your code, and have it used inside the container
directly, usually:

    ./docker-run -v gateway_code

## Examples

You can use any type of open node:

    ./docker-run -b samr21 -h samr21-test1

You can mount your gateway_code and have the gateway API auto reload on code change, working in the background

    ./docker-run -v gateway_code --reloader

You can have the gateway run in the background by using a `-d` or `--daemon` argument

    ./docker-run -d

Instead of launching the API, you can do something inside the container, like building the control node C interface:

    ./docker-run -- python setup.py build_ext

Unit tests 
==========

Build the base image and the tests images

    docker build -t iot-lab-gateway .
    docker build -t iot-lab-gateway-tests tests

Then you run the tests by doing

    docker run -v $PWD:/home/iot-lab-gateway iot-lab-gateway-tests tox

This will start the command `tox` inside the docker container

You should share the current working directory with 

Local integration tests
=======================

This is useful when developing support for new custom nodes, in that case you want to have your node plugged on your host computer, and share it with the container. Then you also run `tox` inside that container, this will do autotesting on the communication between the gateway code and the open node (flashing the autotest firmware, verifying responses on the serial port, etc)

Build the base image and the tests images

    docker build -t iot-lab-gateway .
    docker build -t iot-lab-gateway-tests tests

Then to run the tests you need to:

* know the actual /dev node of your node, and the /dev/ttyON_NODENAME that corresponds, example

    -v /dev/ttyACM0:/dev/ttyON_ARDUINO_ZERO

* modify the tests_utils/cfg_dir to specify the conditions of the tests (board_type containing the value of the TYPE attribute in the Python class in gateway_code/open_nodes/node_nodename.py)

Then, just run (modify the relevant portions)

    docker run -t -v /dev/ttyACM0:/dev/ttyON_ARDUINO_ZERO -v $PWD:/home/iot-lab-gateway -v $PWD/tests_utils/cfg_dir:   /var/local/config -e IOTLAB_GATEWAY_CFG_DIR=/var/local/config --privileged iot-lab-gateway-tests tox -e integration

## Running under macOS

Docker for Mac does not support adding a host device to a container (e.g. `docker run --device`). [source](https://docs.docker.com/docker-for-mac/faqs/#can-i-pass-through-a-usb-device-to-a-container)  
The use of [Docker Toolbox](https://docs.docker.com/toolbox/overview/) is recommended.

Start Docker Toolbox with the Docker Quickstart Terminal, then do this additionnal steps on the boot2docker VM used by Docker Toolbox:
1. Install udev rules.

        $ docker-machine ssh
        docker@default:~$ git clone https://www.github.com/iot-lab/iot-lab-gateway.git && cd iot-lab-gateway
        docker@default:~$ sudo cp bin/rules.d/* /etc/udev/rules.d/.
        docker@default:~$ sudo udevadm control --reload
1. Thanks to the VirtualBox GUI or via VBoxManage command line, add a USB device filter for the device to be used as Open Node.

        $ VBoxManage list usbhost
        $ VBoxManage usbfilter add 1 --target default --name M3 --vendorid 0403 --productid 6010
1. (optionnal) Thanks to the VirtualBox GUI or via VBoxManage command line, add a NAT port forwarding rule to be able to call `http://localhost:8080`from the host.

        $ VBoxManage controlvm default natpf1 "bottle,tcp,127.0.0.1,8080,,8080"
        $ VBoxManage controlvm default natpf1 "serial_redirection,tcp,127.0.0.1,20000,,20000"

Build the docker image and run `docker-run` as explained above.


Testing New Open Nodes using the Docker image
=============================================