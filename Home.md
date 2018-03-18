## Installation on CentOS Redhat

~~~
$ sudo yum -y install epel-release
$ sudo yum -y install wget nano gcc cpp gcc-c++ openssl-devel sqlite-devel git make boost-devel iptables-devel sudo
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ make
$ echo "$(whoami)    ALL=(ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers > /dev/null
$ ./Zeus -start
~~~

## Installation on Debian Ubuntu

~~~
$ sudo apt-get install wget nano gcc cpp g++ libssl-dev libsqlite3-dev git make libboost-all-dev iptables-dev sudo
$ git clone https://github.com/Pryancito/zeusircd.git
$ cd zeusircd
$ make
$ echo "$(whoami)    ALL=(ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers > /dev/null
$ ./Zeus -start
~~~

## SSL and Config

~~~
Don't forget to edit the config, enjoy ! And if you want SSL support install certs by this way:

$ ./gencert
$ nano server.conf 
~~~
[More info](http://www.zeusircd.net)


