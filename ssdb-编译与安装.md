## 编译与安装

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

## 遇到问题与解决

如果出现如下错误:

```
g++ ...deps/snappy-1.1.0/.libs/libsnappy.a: No such file or directory

make[1]: *** [all] Error 1

```

或者

```
g++ ...deps/jemalloc-3.3.1/lib/libjemalloc.a: No such file or directory

make[1]: *** [all] Error 1

```

这是因为 Snappy 或者 Jemalloc 没有编译成功, 这一般是因为你的系统时钟有问题. 可以这样解决:

```sh

$ cd deps/snappy-1.1.0

$ autoreconf --force --install

$ ./configure

$ make

```

或者

```sh

# cd deps/jemalloc-3.3.1

$ autoreconf --force --install

$ ./configure

$ make

```