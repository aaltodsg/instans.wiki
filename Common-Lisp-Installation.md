_Note: In OS X everything else except SBCL is currently installed - if needed - with the configure script explained below, so the other components are only listed here for reference._ 

[Steel Bank Common Lisp](http://www.sbcl.org/): We are currently using v. 1.1.16, but v. 1.1.12 and higher are expected to work.

Steel Bank Mac OS X Installation: SBCL is available on [Brew](http://brew.sh/). Once Brew is installed, SBCL can be installed from the shell with:
`$ brew install sbcl`
Brew is highly recommended for keeping up-to-date with future SBCL releases!

[ASDF](http://common-lisp.net/project/asdf/): Included in the latest SBCL:s. If using another platform you may need to install it separately.

[Quicklisp](http://www.quicklisp.org/): A truly excellent library manager, must-have also for other reasons than INSTANS. Installation instructions are [here](http://www.quicklisp.org/beta/#installation), but if you don't have it yet, the configuration script below will install it.
