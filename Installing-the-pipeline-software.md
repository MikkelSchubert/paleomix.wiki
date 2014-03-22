The following instructions apply to both pipelines included in the
repository. The pipelines require [Python 2.7](http://python.org) and
the Pysam module. [Git](http://git-scm.com/) is recommended to ease
upgrading of the pipeline (see below).


### Obtaining the pipeline source-code
To install a copy of the pipeline, create a git clone as follows:

    $ mkdir -p ~/install
    $ cd ~/install
    $ git clone https://github.com/MikkelSchubert/pypeline.git

or download a ZIP archive containing the repository:

    $ mkdir -p ~/install
    $ cd ~/install
    $ wget https://github.com/MikkelSchubert/pypeline/archive/master.zip
    $ unzip master.zip
    $ mv paleomix-master pypeline


### Installing the pipeline
The least invasive installation is accomplished by updating your
PYTHONPATH and PATH variables as follows (for Bash users):

    $ echo "export PYTHONPATH=\$PYTHONPATH:~/install/pypeline" >> ~/.bashrc
    $ echo "export PATH=\$PATH:~/install/pypeline/bin" >> ~/.bashrc

Alternatively, you can make a local install using the included
'setup.py' script:

    $ cd ~/install/pypeline
	$ python setup.py install --user

Finally, the pipeline can be installed for all users using the same
script:

    $ cd ~/install/pypeline
	$ sudo python setup.py install

Regardless of installation method, you may need to start a new Bash
session for these changes to take effect.


### Installing required modules 
The pipeline requires [Pysam](https://code.google.com/p/pysam/)  v0.7.5+:

    $ curl -O https://pysam.googlecode.com/files/pysam-0.7.5.tar.gz
    $ tar xvzf pysam-0.7.5.tar.gz
    $ cd pysam-0.7.5
    $ python setup.py install --user