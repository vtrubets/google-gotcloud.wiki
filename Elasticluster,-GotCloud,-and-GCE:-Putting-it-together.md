Now we want to spin up a group of machines configured by elasticluster on GCE. The machines should be images with GotCloud already installed. We will think about how to store large raw, intermediate, and output data later.

We will exercise the setup with the 2014 seqshop data. This matches the [GotCloud AWS tutorial](http://genome.sph.umich.edu/wiki/GotCloud:_Amazon_Demo) found on the wiki.

## Goals:
  * create a GotCloud machine image
  * configure a 2 node cluster with these images

## Create a GotCloud machine image

We will be creating a machine image from a Persistent Disk. This will be the base used to build the gateway and compute nodes.

Launch a new instance on the Compute Engine. Instance details:

    Name: elasticluster-gotcloud
    Machine type: n1-standard-1 (1 vCPU, 3.8 GB memory)
    Zone: us-central1-a
    Base image: Ubuntu-1404-trusty-v20150316Canonical, Ubuntu, 14.04 LTS, amd64 trusty image built on 2015-03-16

Add SSH keys to instance using the Developers Console. Click on the running image, scroll down to SSH keys section and paste in your public key. This key must match the key that you configured your `gcloud` client with. (I had issues with this earlier. I had had to copy my public key into the default place that `gcloud` expects) 

Connect to instance.

    gcloud compute ssh elasticluster-gotcloud

Install GotCloud:

The bootstrap script provides all of the steps [here](https://github.com/vtrubets/google-gotcloud/blob/master/scripts/gotcloud_bootstrap_script.sh). Note that this script is more a set of notes than a true bootstrap script.

Test the GotCloud installation:

    mkdir gotcloud_test
    gotcloud align --test ./gotcloud_test
    gotcloud snpcall --test ./gotcloud_test

Both of these pass.

Next we terminate the instance while keeping the Persistent Disk:

    $ gcloud compute instances delete elasticluster-gotcloud --keep-disks boot

Make a machine image from the Persistent Disk:

    $ gcloud compute images create elasticluster-gotcloud-node --source-disk elasticluster-gotcloud --source-disk-zone us-central1-a

Check that the new image exists

   $ gcloud compute images list

Excellent, it should appear right at the top of the list.

## Configure a Cluster of `elasticluster-gotcloud-node` Machines

I am using the same template I created for testing elasticluster, except spinning up machines with the image we just created. The file is not uploaded to github because it contains some sensitive information.

Start your GotCloud cluster:

    elasticluster start -v gce-gotcloud

-------------
### Problem:  
Elasticluster cannot find custom images. Appears to be improper API use.

### Solution:  
Modified elasticluster code to use relative paths when requesting image information.
-------------

Connect to your cluster:

    $ elasticluster ssh gce-gotcloud

Pull down the example data:

    $ mkdir -p ~/seqshop
    $ cd ~/seqshop
    $ wget http://www.sph.umich.edu/csg/mktrost/seqshopExampleDec2014.tar.gz
    $ tar xvf seqshopExampleDec2014.tar.gz

Run the alignment found in [scripts/gotcloud_bootstrap_script.sh](https://github.com/vtrubets/google-gotcloud/blob/master/scripts/gotcloud_bootstrap_script.sh).

The command for launching alignment jobs across the cluster:

$ ${GC}/gotcloud align                       \
    --conf ${SS}/gotcloud.conf               \
    --numjobs 4                              \
    --batchtype sge                          \
    --base_prefix ${SS}                      \
    --outdir ${OUT}

----------
### Problem:
    Can't locate LWP/UserAgent.pm in @INC (you may need to install the LWP::UserAgent module) (@INC contains: /etc/perl /usr/local/lib/perl/5.18.2 /usr/local/share/perl/5.18.2 /usr/lib/perl5 /usr/share/perl5 /usr/lib/perl/5.18 /usr/share/perl/5.18 /usr/local/lib/site_perl .) at /home/vasya/gotcloud/scripts/gcphonehome.pl line 21.
    BEGIN failed--compilation aborted at /home/vasya/gotcloud/scripts/gcphonehome.pl line 21.

### Solution:
install libwww-perl:

    perl -MCPAN -e 'install Bundle::LWP'

We should make sure this is included in the machine image from the start.
----------
### Problem:
    ###### 1 commands failed ######
    Processing finished in 180 secs WITH ERRORS.  Check the logs:
        /home/trubetsk/seqshop/output/Makefiles/alignAll.Makefile.err
        /home/trubetsk/seqshop/output/Makefiles/alignAll.Makefile.log

Checking the log:

    Batch job '18' completed without setting /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12017~autorm.sh.ok or /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12017~autorm.sh.err - something is wrong
    make: *** [HG00553] Error 99
    make: *** Waiting for unfinished jobs....
    Batch job '17' completed without setting /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12015~autorm.sh.ok or /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12015~autorm.sh.err - something is wrong
    make: *** [HG00551] Error 99
    Batch job '20' completed without setting /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12020~autorm.sh.ok or /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12020~autorm.sh.err - something is wrong
    make: *** [HG00641] Error 99
    Batch job '19' completed without setting /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12019~autorm.sh.ok or /home/trubetsk/seqshop/output/Makefiles/jobfiles/GCb_12019~autorm.sh.err - something is wrong
    make: *** [HG00640] Error 99

### Solution:    
The script that is executed on nodes does not use bash. You can pass grid engine flags through a config file `sge.options` that is located in the directory you launch from. We add the flag `#$ -S /bin/bash` to this file.

----------

We can then run the SNP calling from the command stored in [scripts/gotcloud_snpcall_test.sh](https://github.com/vtrubets/google-gotcloud/blob/master/scripts/gotcloud_snpcall_test.sh).

# Success!

We are able to spin up a small cluster with GotCloud installed, and run a small alignment and variant calling experiment.

## Notes:
  * We really need to figure out how the storage across the cluster is working. Is a drive mounted to each node? (Yes. An NFS mounted drive appears to be distinct from whatever drive mounting the GCE API docs refer to. The `~` directory is mounted to each node)
  * Ran into same issue with PyPI Ansible that @mbookman reported. Had to downgrade to 1.7.2