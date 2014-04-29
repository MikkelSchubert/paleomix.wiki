The following instructions apply to both pipelines included in the
repository. The pipelines require [Python 2.7](http://python.org) and
the Pysam module. [Git](http://git-scm.com/) is recommended to ease
upgrading of the pipeline (see below). Note that the pipeline has been
developed for 64 bit systems, and has not been tested on 32 bit systems!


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
The pipeline requires [Pysam](https://github.com/pysam-developers/pysam/)  v0.7.5+. The easiest way to install pysam is using the 'pip' command. The following commands installs Pysam for the current user only, to install it system-wide, simply remove the "--user" flag and sudo:

    $ pip install --user pysam

Alternatively, Pysam may be installed manually:

    $ curl -O https://pypi.python.org/packages/source/p/pysam/pysam-0.7.7.tar.gz
    $ tar xvzf pysam-0.7.7.tar.gz
    $ cd pysam-0.7.7
    $ python setup.py install --user