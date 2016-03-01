1. EMACS compile Error
     
**Dumping under the name emacs**

\****************************************************

**Warning: Your system has a gap between BSS and the**

**heap (2458463 bytes).  This usually means that exec-shield**

**or something similar is in effect.  The dump may**

**fail because of this.  See the section about**

**exec-shield in etc/PROBLEMS for more information.**

\****************************************************

Error appears after docker-machine updated version of used boot2docker OS to  4.1.17.
**Solution:**
log into VM 

    $ docker-machine ssh <vm-name>

and after you switched to a root user, set ```kernel.randomize_va_space``` option to ```0```

    $ sudo su
    $ echo 0 > /proc/sys/kernel/randomize_va_space

after all try to build a docker image of emacs again.



