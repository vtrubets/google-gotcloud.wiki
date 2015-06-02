## Setup ##

Spin up a machine: n1-standard-1 (1 vCPU, 3.8 GB memory), Debian GNU/Linux 7.8 (wheezy) amd64 with backports kernel and SSH packages built on 2015-05-26


## GotCloud ##
Install dependencies:

    $ sudo apt-get update
    $ sudo apt-get install make cmake default-jre libncurses5 libncurses5-dev zlib1g-dev git

Installing libssl0.9.8:

    $ wget http://ftp.us.debian.org/debian/pool/main/o/openssl/libssl0.9.8_0.9.8o-4squeeze14_amd64.deb
    $ sudo dpkg -i libssl0.9.8_0.9.8o-4squeeze14_amd64.deb

Installing libwww for perl:

    $ sudo apt-get install libwww-perl

Install from source:

    $ git clone https://github.com/statgen/gotcloud.git
    $ cd gotcloud
    $ scripts/check_requirements.sh
    $ cd src; make; cd ..

The check requirements did not recognize my libssl. It also did not find umake which I could not install.

## Testing ## 
Alignment:

    $ ~/gotcloud/gotcloud align --test ~/testalign
    Removing any previous results from: /home/vasya/testalign/aligntest
    Running GOTCLOUD TEST, test log in: /home/vasya/testalign/aligntest.log
    File sizes of 10 FASTQ input files referenced in '/home/vasya/gotcloud/test/align/indexFile.txt' = 0.00 GB
    Total temp space will be about 0.00 GB
    Total space for BAM files will be about 0.00 GB
    Be sure you have enough space to hold all this data
    Created /home/vasya/testalign/aligntest/Makefiles/align_Sample1.Makefile
    Created /home/vasya/testalign/aligntest/Makefiles/align_Sample2.Makefile
    Created /home/vasya/testalign/aligntest/Makefiles/align_Sample3.Makefile
    ---------------------------------------------------------------------
    Waiting while samples are processed...
    Running make -f /home/vasya/testalign/aligntest/Makefiles/alignAll.Makefile > /home/vasya/testalign/aligntest/Makefiles/alignAll.Makefile.log 2> /home/vasya/testalign/aligntest/Makefiles/alignAll.Makefile.err...

    Processing finished in 42 secs with no errors reported
    Results from DIFF will be in /home/vasya/testalign/diff_logfiles_results.txt
    Successful comparison of data in '/home/vasya/testalign/aligntest' and '/home/vasya/gotcloud/test/align/expected/aligntest'
    Successfully ran the test case, congratulations!

Variant calling:

    $ ~/gotcloud/gotcloud snpcall --test ~/testsnpRemoving any previous results from: /home/vasya/testsnp/umaketest
    Running GOTCLOUD TEST, test log in: /home/vasya/testsnp/umaketest.log
    Results from DIFF will be in /home/vasya/testsnp/diff_logfiles_results_snpcall.txt
    Successful comparison of data in '/home/vasya/testsnp/umaketest' and '/home/vasya/gotcloud/test/umake/expected/umaketest'
    Successfully ran the test case, congratulations!
