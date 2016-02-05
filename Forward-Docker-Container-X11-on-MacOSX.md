The use case that we have to deal with, is to jumping over remote host(virtualbox) into container itself and it is possible with a following tooling.
First of all install all what we need for it:
```
$ brew install socat
$ brew cask install xquartz
```
[socat](http://linux.die.net/man/1/socat) will help us with redirecting X11 socket and [XQuartz](http://www.xquartz.org/) have to enable an X11 view on your OSX desktop.

after that start xquartz

```
$ open -a XQuart
``` 
if echo check the value of ```DISPLAY``` env variable it have to look pretty much like this:
```
$ echo $DISPLAY
/private/tmp/com.apple.launchd.79nlQXeRqF/org.macosforge.xquartz:0
```
from now on execute in your native MacOSX Terminal(for sure, it can be also iTerm)

```
$ socat TCP-LISTEN:6000,reuseaddr,fork UNIX-CLIENT:\"$DISPLAY\"
```

ok. socket is open, now check an IP of your VM, in my case, it looks like this:
``` 
$ ifconfig
...
vboxnet2: flags=8943<UP,BROADCAST,RUNNING,PROMISC,SIMPLEX,MULTICAST> mtu 1500
	ether 0a:00:27:00:00:02
	inet 192.168.99.1 netmask 0xffffff00 broadcast 192.168.99.255
...
```

An IP that we need to provide to container is in that case ```192.168.99.1```.
```
$ docker run -e DISPLAY=192.168.99.1:0  <your_image>
```

that it! you have to see a container's GUI in a XQuart window.

if you experience any problems, take a look [here](https://github.com/docker/docker/issues/8710), it covers any possible edge cases, that a folk have to deal with.


