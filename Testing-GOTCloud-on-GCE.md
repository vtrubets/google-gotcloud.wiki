# Single machine GOTCloud implementation:

Setup very simple so far:
downloaded `gcloud compute` tool
signed into my umich google account using OAuth
set Hyun's gotGoogleCloud as my default project

The initial goal is to run the umich sequencing workshop data (alignment and variant calling) on a single VM.

### Seq Shop instructions and data:
  - [setting up and aligntment](http://genome.sph.umich.edu/wiki/SeqShop:_Sequence_Mapping_and_Assembly_Practical,_May_2015)
  - [variant calling](http://genome.sph.umich.edu/wiki/SeqShop:_Variant_Calling_and_Filtering_for_SNPs_Practical,_May_2015)

## Single VM GOTCloud:
Fire up an instance and follow the instructions for installation and alignment.

Notes:
  * Selected the smallest instance in terms of CPU and RAM.
  * Used an Ubuntu 14.04 Trusty image.
  * Could not point `gcloud` to my existing ssh keys. Had to copy them into the defaults it looks for.
  * GotCloud dependencies were a pain. Had to install:
    - make
    - cmake
    - default-jre (java)
    - gcc
    - g++
    - libncurses5 libncurses5-dev (samtools dep)
    - zlib1g-dev (perl compression library)


# Success!
I am able to align and call variants using GOTCloud on a single machine using Google Compute Engine. I didn't check the results, but everything ran smoothly.


