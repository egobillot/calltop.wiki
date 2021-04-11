# python tracing with calltop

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

If it not the case, you have to build python3 !
#### Build python with the --with-dtrace flags (only available with python3)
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

This time you should see the notes from readelf. You can install your build in the default location with:

    make -j8 install

You can now use calltop to trace your python code. Run 
`sudo calltop.py ` and press `t`.

On the bottom line you will see : `Attach probe to:`

Type the pid you want to trace.
