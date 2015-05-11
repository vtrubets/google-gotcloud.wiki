== Covered: ==
; NHLBI/InPSYght meeting presentation?
:   Present either next week or the following. Likely update with the current set of experiments on google cloud. Will have to check whether it is is worthwhile to present previous experience.
; Google Cloud Storage
:   The NFS looks like a great workaround.
; GotCloud errors
:   Worked through the errors I encountered. Turns out that the remote shell was not bash, but something else. The solution is to specify that /bin/bash be used on compute nodes by passing a flag. 

== Going Forward: ==
Scale up the experiments. Set up on the 24 WGS samples. We want to convert these back to FASTQ files, perform alignment, and then variant calling. The biggest issue is tuning our cluster to this: getting large drives, selecting appropriate machine images.

