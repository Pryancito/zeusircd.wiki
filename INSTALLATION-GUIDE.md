## Installation on CentOS Redhat

~~~
$ sudo yum -y install epel-release
$ sudo yum -y install wget nano gcc cpp gcc-c++ openssl-devel sqlite-devel git make icu-devtools gettext libmaxminddb-devel libmysqlclient-devel
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ ./configure
$ make
$ ./Zeus -start
~~~

## Installation on Debian Ubuntu

~~~
$ sudo apt-get install nano gcc cpp g++ libssl-dev libsqlite3-dev git make gettext libicu-dev openssl libmaxminddb-dev libmysqlclient-dev
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ ./configure
$ make
$ ./Zeus -start
~~~

## Installation on FreeBSD 12

~~~
# pkg install gcc8 sqlite3 gmake gettext git bash nano libmaxminddb mysql57-client
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ ./configure
$ gmake -f Makefile.bsd
$ ./Zeus -start
~~~

## SSL and Config

~~~
Don't forget to edit the config, enjoy !
If you want SSL support install certs by this way:
$ cd tools
$ ./gencert
Don't forget to edit the config, enjoy !
$ nano zeus.conf 
~~~
[More info](http://www.zeusircd.net)


