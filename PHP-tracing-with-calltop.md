# PHP tracing with calltop
## Prerequisite
### SystemTap probe descriptors

eBPF tracing based on usdt use the SystemTap probes. If your binary does not contains such probe it won't be possible to attach BPF to it.

#### PHP

Make sure your php has been build with `./configure --enable-dtrace`. With the help of readelf you will see in the core notes if there is  SystemTap probe descriptors.

`readlelf -n $(which php) |grep Name`

    Name: request__startup
    Name: request__shutdown
    Name: compile__file__entry
    Name: compile__file__return
    Name: function__return
    Name: function__entry
    Name: execute__entry
    Name: execute__return
    Name: execute__entry
    Name: execute__return
    Name: error
    Name: exception__thrown
    Name: exception__thrown
    Name: exception__caught

#### php-fpm

If you use php-fpm in nginx or apache, you have to make sure php-fpm has been build with `./configure --enable-dtrace`. It has to reports SystemTap probe descriptors like above. Use this command line to check : `readelf -n $(which php-fpm7.4) `.

### USE_ZEND_DTRACE=1
To enable at runtime the probe you have to set an environment varibale : `USE_ZEND_DTRACE=1`

    $ USE_ZEND_DTRACE=1 php helloworld.php
you can also add it to you environment variable list. `export USE_ZEND_DTRACE=1`

For php-fpm, in the case it is launch by systemd, you can add ` Environment="USE_ZEND_DTRACE=1"` in its unit file `/usr/lib/systemd/system/php7.4-fpm.service`

     [Unit]
     Description=The PHP 7.4 FastCGI Process Manager
     Documentation=man:php-fpm7.4(8)
     After=network.target

     [Service]
     Type=notify
     Environment="USE_ZEND_DTRACE=1"
     ExecStart=/usr/sbin/php-fpm7.4 --nodaemonize --fpm-config /etc/php/7.4/fpm/php-fpm.conf 
     ExecStartPost=-/usr/lib/php/php-fpm-socket-helper install /run/php/php-fpm.sock /etc/php/7.4/fpm/pool.d/www.conf 74
     ExecStopPost=-/usr/lib/php/php-fpm-socket-helper remove /run/php/php-fpm.sock /etc/php/7.4/fpm/pool.d/www.conf 74
     ExecReload=/bin/kill -USR2 $MAINPID

     [Install]
     WantedBy=multi-user.target

