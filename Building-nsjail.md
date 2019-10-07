This page describes how to build nsjail in Ubuntu 18.04 LTS.

* Install dependencies: `sudo apt install flex bison libprotobuf-dev libnl-route-3-dev protobuf-compiler`.
* `make`

That's it.

(Surprise! You can read [the Dockerfile](https://github.com/NeoHOJ/nsjail/blob/hoj/dev/Dockerfile).)

To test, you can try to run the following command:

`./nsjail -Mo -R /bin -R /lib -R /lib64 -- /bin/cat`

This bind-mounts minimal file system to run the program and launches the program `cat`, reading from stdin and put in stdout. Upon a successful start (not the case when command line argument parsing fails), there should be a line of the form

```
[S][...] __STAT__:0 info = 'nsjail for HOJ: ...'
```

When you press <kbd>Ctrl</kbd>+<kbd>C</kbd>, it will kill the program with SIGKILL, printing out more information.