## Compile and Install

```sh
$ git clone https://github.com/left2right/ssdb
$ cd ssdb
$ make 
$ make install PREFIX=../your/direcotry

# start master
$  cd  ../your/direcotry
$ ./ssdb-server ssdb.conf

# or start as daemon
$ ./ssdb-server -d ssdb.conf -s start

# ssdb command line
$ ./tools/ssdb-cli -p 8888

# stop ssdb-server
$ ./ssdb-server ssdb.conf -s stop
 # for older version
$ kill `cat ./var/ssdb.pid`
```
