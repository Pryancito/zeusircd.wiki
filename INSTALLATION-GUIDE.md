## Installation of QPID PROTON ON ALL SYSTEMS

~~~
$ sudo apt install gcc g++ cmake cmake-curses-gui uuid-dev libssl-dev libsasl2-2 libsasl2-dev libsasl2-modules swig python-dev ruby-dev
$ wget https://apache.brunneis.com/qpid/proton/0.33.0/qpid-proton-0.33.0.tar.gz
$ tar -xzf qpid-proton-0.33.0.tar.gz
$ cd qpid-proton-0.33.0
$ mkdir build
$ cd build
$ cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DSYSINSTALL_BINDINGS=ON
$ sudo make install
~~~

## Installation on CentOS 8

~~~
$ sudo yum -y install epel-release
$ sudo yum -y install centos-release-scl
$ sudo yum -y install devtoolset-8
$ scl enable devtoolset-8 bash
$ sudo yum -y install wget nano gcc cpp gcc-c++ openssl-devel sqlite-devel git make icu-devtools gettext libmaxminddb-devel MariaDB-client MariaDB-shared qpid-proton-cpp-devel yaml-cpp
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ ./configure
$ make
$ ./Zeus -start
~~~

## Installation on Debian 10

~~~
$ sudo apt-get install nano gcc cpp g++ libssl-dev libsqlite3-dev git make gettext libicu-dev openssl libmaxminddb0 libmaxminddb-dev mmdb-bin libmariadb-dev libqpid-proton-cpp12-dev libyaml-cpp-dev
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ ./configure
$ make
$ ./Zeus -start
~~~

## Installation on Ubuntu 18.04

~~~
$ sudo add-apt-repository ppa:qpid/released
$ sudo apt-get install nano gcc cpp g++ libssl-dev libsqlite3-dev git make gettext libicu-dev openssl libmaxminddb0 libmaxminddb-dev mmdb-bin libmariadb-dev libqpid-proton-cpp12-dev libyaml-cpp-dev
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ ./configure
$ make
$ ./Zeus -start
~~~
## Installation on FreeBSD 12

~~~
# pkg install gcc8 sqlite3 gmake gettext git bash nano libmaxminddb mariadb103-client cmake yaml-cpp
# git clone https://github.com/apache/qpid-proton.git
# cd qpid-proton
# mkdir build && cd build && cmake .. && gmake all && gmake test && gmake install
$ git clone https://github.com/Pryancito/zeusircd.git
"Change mariadb to mysql on headers of zeusircd/include/mysql.h"
$ cd zeusircd
$ ./configure
$ gmake -f Makefile.bsd
$ ./Zeus -start
~~~

## SSL and Config

~~~
If you want SSL support install certs by this way:
$ cd tools
$ ./gencert
Don't forget to copy and edit the config, enjoy !
$ cp example.yaml zeus.yaml
$ nano zeus.yaml
~~~
[More info](http://zeusircd.net)