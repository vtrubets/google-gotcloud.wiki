== Launch Cluster ==

I'm using a gateway (n1-standard-2) and 1 compute node n1-highmem-2. This is with the debian-based image and the default SLURM playbook.

Launch cluster:

    $ elasticluster start gotcloud

Attach Persistent Disk and export this via NFS:

    $ ansible-playbook -M library/ -i ~/.elasticluster/storage/ansible-inventory.gotcloud ansible/tasks/nfs_mount_drive_slurm.yml 

We have to modify the SLURM configuration in order to use all of the CPUs available on our machine.

Stop SLURM daemon on headnode:
    
    sudo /etc/init.d/slurm-llnl stop

Stop SLURM daemon on client:

   ssh compute001
   sudo /etc/init.d/slurm-llnl stop

Edit the slurm_llnl.conf. Add these lines:

    SelectType=select/cons_res
    SelectTypeParameters=CR_CPU_Memory

Copy out to node:

    sudo scp /etc/slurm-llnl/slurm.conf compute001:/etc/slurm-llnl/slurm.conf

Restart slurmctld daemon on headnode:
 
    sudo /etc/init.d/slurm-llnl start

Restart slurmd on daemon on clients:

    ssh compute001
    sudo /etc/init.d/slurm-llnl start




