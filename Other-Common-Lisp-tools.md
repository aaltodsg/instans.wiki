If you have any plans for developing in Common Lisp, three other components are highly recommended:

1. A good Emacs. We are using [Aquamacs](http://aquamacs.org/) on OS X.

2. [Slime](http://www.common-lisp.net/project/slime/): Creates the Lisp development environment on emacs. It is available also on [quicklisp](http://www.quicklisp.org/), which makes updating easier.

3. [Quicklisp-slime-helper](https://github.com/quicklisp/quicklisp-slime-helper): "Makes it easy to use Slime from quicklisp"

Some configuration is needed. The following slime-related lines in your `~/.emacs` file do the trick:

```
------------ .emacs ---------- .emacs ------------

    (load "~/quicklisp/slime-helper.el") ; your quicklisp directory
    (add-to-list 'load-path "~/Dev/Lisp/Slime/")  ; your SLIME directory
    (add-to-list 'load-path "~/Dev/Lisp/Slime/contrib")  ; your SLIME directory
    (setq inferior-lisp-program "/usr/local/bin/sbcl") ; your Lisp system path
    (require 'slime)
    (require 'slime-autoloads)
    (slime-setup '(slime-fancy slime-asdf))
    (slime-setup '(slime-repl slime-editing-commands slime-scratch slime-asdf))
    (add-hook 'slime-mode-hook
          (lambda ()
              (unless (slime-connected-p)
                (save-excursion (slime)))))

-----end-lisp-----
```