It would be good to integrate this directly into elasticluster, but unfortunately their system is not amernable to modification. The maintainers were also unresponsive. This approach uses the inventory that elasticluster generates, as well as the `nfsexports` module that they created and shipped with elasticluster.

The Ansible playbook I'm using is located [here](https://github.com/vtrubets/google-gotcloud/blob/master/ansible/nfs_mount_drive.yml).

The playbook requires the `nfsexports` module. I'm storing a copy in the `./library` directory relative to the where you execute the playbook. Additionally, I reference the inventory generated when elasticluster starts your cluster.

First we start a cluster called `nfs-test`. It is defined in my elasticluster configuration file. Start with the command:

    $ elasticluster start nfs-test

Then execute the playbook:

    $ ansible-playbook -M library/ -i ~/.elasticluster/storage/ansible-inventory.nfs-test ansible/nfs_mount_drive.yml

Et Viola. We create and mount a drive across the entire cluster.