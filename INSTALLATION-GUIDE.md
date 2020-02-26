## Installation on CentOS 7

~~~
$ sudo yum -y install epel-release
$ sudo yum -y install centos-release-scl
$ sudo yum -y install devtoolset-7
$ scl enable devtoolset-7 bash
$ sudo yum -y install wget nano gcc cpp gcc-c++ openssl-devel sqlite-devel git make icu-devtools gettext libmaxminddb-devel MariaDB-client MariaDB-shared qpid-proton-cpp-devel libyaml-cpp-devel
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