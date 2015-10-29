_Note: In OS X everything else except SBCL is currently installed - if needed - with the configure script explained below, so the other components are only listed here for reference._ 

### SBCL

[Steel Bank Common Lisp](http://www.sbcl.org/): We are currently using v. 1.1.16, but v. 1.1.12 and higher are expected to work.

#### Mac OS X

SBCL is available on [Brew](http://brew.sh/). Once Brew is installed, SBCL can be installed from the shell with:

```bash
$ brew install sbcl
```

Brew is highly recommended for keeping up-to-date with future SBCL releases!

#### Linux

Some Ubuntu distributions has sbcl included by default. Ubuntu 12.04 has v. 1.0.55.0.debian, i.e. too old for INSTANS. Ubuntu 14.04 has 1.1.14.debian, which is fine. The version can be checked with:

```
$ sbcl --version
```

(If you do accidentally start sbcl, `(quit)` exits)

Upgrading the sbcl can be done with apt-get. After checking that your package list is up-to-date (`sudo apt-get update`) upgrade with:

```bash
$ sudo apt-get upgrade sbcl
```

(Note: This will overwrite an older sbcl version - if you need both, please make the necessary arrangements.)

Latest Ubuntu distributions do not have SBCL by default. To install SBCL and the required dependencies, use:

```bash
$ sudo apt-get install sbcl curl
```

Install buildapp from <http://www.xach.com/lisp/buildapp/>. For example, use the following sequence:
 
```bash
wget http://www.xach.com/lisp/buildapp.tgz
tar xf buildapp.tgz
cd buildapp-1.5.5
sudo make DESTDIR=/usr install
```

### ASDF

[ASDF](http://common-lisp.net/project/asdf/): Included in the latest SBCLs, e.g. in the brew-installation for OS X explained above. If using another platform you may need to install it separately.

#### Linux

ASDF is a separate module in the sbcl debian (e.g. Ubuntu) versions. To activate ASDF, start SBCL with

```bash
$ sbcl
```

Then load the module with:

```
* (require "asdf")
```

This line should return: ("ASDF"). Make sure it is the latest version by using asdf to load itself:

```
* (asdf:load-system :asdf)
```

Should return: `T`. If the above fails (asdf wasn't included afterall), first install quicklisp (see below) and use it to load asdf:

```
* (ql:quickload "asdf")
```

SBCL can now be exited with

```
* (quit)
```

### Quicklisp

[Quicklisp](http://www.quicklisp.org/): A truly excellent library manager, must-have also for other reasons than INSTANS. Installation instructions are [here](http://www.quicklisp.org/beta/#installation), but if you don't have it yet, the configuration script below will install it.

### Next steps

When SBCL and ASDF are ok, you are ready to proceed to [downloading, configuring and building INSTANS](https://github.com/aaltodsg/instans/wiki/Downloading,-configuring-and-building-INSTANS).
