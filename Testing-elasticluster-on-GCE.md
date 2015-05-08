These are notes on running the tutorial document sent to Hyun by the GCE team.

## Goal
Start and excercise a cluster of machines with SGE using GCE.

## Workflow:
Create a virtualenv:

    $ virtualenv elasticluster  
    $ source elasticluster/bin/activate  

Install an older setuptools (pip):

    $ pip install setuptools==9.1  


Install an older ansible (pip):

    $ pip install ansible==1.7.2  

install elasticluster (from github):

    $ cd elasticluster
    $ git clone https://github.com/mbookman/elasticluster.git src
    $ cd src
    $ python setup.py install
    $ pip uninstall --yes google-api-python-client
    $ pip install google-api-python-client


## Notes:
  * Matt Bookman also provided instructions for installing a google-fork of elasticluster, and the pip version. Not sure what the recommended practice is.