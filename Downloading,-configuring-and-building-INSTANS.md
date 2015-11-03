1) Clone the repository from github:

`$ git clone https://github.com/aaltodsg/instans.git`

2) Change to directory `instans`:

`$ cd instans`

3) Run the configuration and build script

**Note 8.6.2015: Moving into a new build script due to heap size and compatibility issues with sbcl!! Current MAC installation sequence is:**

    $ ./configure
    $ make

**The rest of this step requires updating. Step 4 below is valid!!!**

`$ ./configure --clean`  for Mac OS X

`$ ./configure_linux --clean`  for Linux (Checked with Ubuntu. This also requires cURL: `sudo apt-get install curl`.)

It initializes the system:
* Checks that your Lisp configuration is suitable for INSTANS
* Downloads and installs quicklisp.lisp, if it is not installed yet
* Creates a custom SBCL core that contains INSTANS
* Downloads Sparql test cases from w3.org, if not downloaded yet.
* Downloads JQuery DataTables that are used to present the Sparql test case coverage.

Note1: Currently the first installation has to be done with the `--clean` option, otherwise the installation halts when it cannot find an existing binary. Also, there may be some warnings with the first configuration, which don't appear anymore when running configure again without --clean. To be fixed.

Note2: The configure-script assumes that curl, tar, and unzip are installed in your system.

Note3: The configure-script uses bash as the shell. It should be available in most default configurations, but if not (e.g. [FreeBSD](https://www.freebsd.org/doc/en/articles/linux-users/shells.html)), needs to be provided.

Options:

`$ ./configure --clean`

Re-compiles everything, i.e. cleans any previous installations of INSTANS.

_WARNING: The --clean option also re-installs quicklisp, removing e.g. quicklisp-slime-helper in the process. Use with caution, if you already have a custom installation and like your settings!_

4) Set the environment variable `$INSTANS_HOME` to point to the `instans` home directory

_(This is not a strict requirement, but all of our example scripts assume that instans can be run with `$INSTANS_HOME/bin/instans`, so it is highly recommended.)_

To set the environment variable in OS X add the following line to a file named either `.profile` or `.bash_profile` in your home (`~`) directory:

`export INSTANS_HOME=/Users/where-ever-you-cloned-this-git/instans`
