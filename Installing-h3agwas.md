# Background

The h3agwas pipeline can be run in different environments; the requirements differ. The different modes are described in detail below
* Running on Docker/Singularity. This is the easiest way of running h3agwas. We have a set of Docker containers that have all the required executables and libraries.
* Running natively on a local computer -- this is requires a number of external executables and libraries to be installed..
* Running with a scheduler -- Nextflow supports a range of schedulers. Our pipeline supports using docker or running natively.
* Running on Amazon EC2.  You need to have Amazon AWS credentials (and a credit card). Our EC2 pipeline uses Docker so this is very easy to run.
* We have also used Docker swarm. If you have a Docker swarm it's easy to do.

We now explore these in details

# Basic requirements

**All** modes of h3agwas have the following requirements

* Java 8

* Nextflow. To install Nextflow, run the command below. It creates a _nextflow_ executable in the directory you ran the command. Move the executable to a directory on the system or user PATH and make it executable

    `curl -fsSL get.nextflow.io | bash`
* Install the scripts
    `git clone https://github.com/h3agwas`

# Installing with Docker

Install docker on your computer(s). Docker is available on most major platforms.  See [the Docker documentation](https://docs.docker.com/) for installation for your platform. Simarily, this will work with Singularity.
    
That's it. 

# Installing to run natively

This requires a standard Linux installation or macOS. It requires _bash_ to be available as the shell of the user running the pipeline.

The following code needs to be installed and placed in a directory on the user's PATH.


* plink 1.9
* R (3.3 or later)
* LaTeX (easiest is texlive)
* python 3.5 or later. pandas, numpy and openpyxl need to be installed. You can instally these by saying: `pip3 install pandas`  etc

* Perl 5.10 or later. You need to install several BioPerl libraries

   ```cpan install Bio::DB::Fasta
         cpan install Bio::DB::Fasta
         cpan install Text::LevenshteinXS
         cpan install Data::Printer
    ```
