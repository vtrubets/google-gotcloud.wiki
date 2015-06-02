## Setup ##

Spin up a machine: n1-standard-1 (1 vCPU, 3.8 GB memory), Debian GNU/Linux 7.8 (wheezy) amd64 with backports kernel and SSH packages built on 2015-05-26


## GotCloud ##
Install dependencies:

    $ sudo apt-get update
    $ sudo apt-get install make cmake default-jre libncurses5 libncurses5-dev zlib1g-dev git

Installing libssl0.9.8:

    $ wget http://ftp.us.debian.org/debian/pool/main/o/openssl/libssl0.9.8_0.9.8o-4squeeze14_amd64.deb
    $ sudo dpkg -i libssl0.9.8_0.9.8o-4squeeze14_amd64.deb

Install from source:

    $ git clone https://github.com/statgen/gotcloud.git
    $ cd gotcloud
    $ scripts/check_requirements.sh
    $ cd src; make; cd ..

The check requirements did not recognize my libssl. It also did not find umake which I could not install.