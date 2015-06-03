== Launch Cluster ==

I'm using a gateway (n1-standard-2) and 1 compute node n1-highmem-2. This is with the debian-based image and the default SLURM playbook.

Launch cluster:

    $ elasticluster start gotcloud

Attach Persistent Disk with BAMs:

    $ gateway_image=$(gcloud compute instances list | grep $gateway_ip - | cut -d ' ' -f 1)
    $ gcloud compute instances attach-disk ${gateway_image} --disk=data-thousand-genomes

TODO: create an ansible playbook for this (check out http://docs.ansible.com/guide_gce.html)

Export this via NFS:

    $ ansible-playbook -M library/ -i ~/.elasticluster/storage/ansible-inventory.gotcloud ansible/tasks/nfs_mount_drive_slurm.yml 

Download reference data. (Should put this in gotcloud-base image).


