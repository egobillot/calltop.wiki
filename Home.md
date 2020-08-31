## Welcome to the calltop wiki!
### Troubleshooting python tracing
You do not succeed in tracing your python's code ? Let's check your python binary:

Use readelf to check if you have in the notes stapsdt segments. Here is what you should have.

    $ readelf -n $(which python3) | grep Name
        Name: gc__start
        Name: gc__done
        Name: audit
        Name: import__find__load__start
        Name: import__find__load__done
        Name: function__return
        Name: line
        Name: function__entry


The python package that comes with ubuntu 20.04 is built with the systemTap support. It means you can use calltop to trace you python3 code.

If it not the case, we will build python !
#### Build python with the --with-dtrace flags
Here is how to build python from the sources. Tested on ubuntu (adapt for your distrib)

First get the sources:

    wget https://www.python.org/ftp/python/3.7.1/Python-3.7.1.tar.xz
    tar xf Python-3.7.1.tar.xz

Make sure you have the build dependencies installed:
    
    apt-get install build-essential libssl-dev zlib1g-dev libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev libffi-dev libgdbm-dev libdb5.3-dev libbz2-dev libexpat1-dev liblzma-dev
    apt-get install systemtap-sdt-dev

Build it:

     cd Python-3.7.1 && ./configure --enable-optimizations --with-dtrace && make -j
     readelf -n ./python

This tilme you should see the notes from readelf. You can install your build in the default location with:

    make -j8 install