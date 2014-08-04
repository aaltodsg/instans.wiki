1. Clone the repository from github.

`git clone https://github.com/aaltodsg/instans.git`

2. Change to directory `instans`

_$ cd instans_

3. Run the configuration and build script

`./configure`

It initializes the system:
* Checks that your Lisp configuration is suitable for INSTANS
* Downloads and installs quicklisp.lisp, if it is not installed yet
* Creates a custom SBCL core that contains INSTANS
* Downloads Sparql test cases from w3.org, if not downloaded yet.
* Downloads JQuery DataTables that are used to present the Sparql test case coverage.
The `./configure` script assumes that `curl`, `tar`, and `unzip` are installed in your system.

Additional options:

`$ ./configure --clean`

Re-compiles everything, i.e. cleans any previous installations of INSTANS. _WARNING: The --clean option also re-installs quicklisp, removing e.g. quicklisp-slime-helper in the process. Use with caution, if you already have a custom installation and like your settings!_