## ssdb配置文件说明
### 注意事项
1. 配置文件缩紧必须用TAB键

3. 更多详细解释见下面配置文件说明

### 配置文件
```sh

# ssdb-server config
# MUST indent by TAB!

# relative to path of this file, directory must exists
# workdir 数据保存的目录，需要指定
work_dir = ./var
# pidfile 进程号保存的路径文件，需要指定
pidfile = ./var/ssdb.pid

server:
	# ip默认监听 127.0.0.1 本地回路网络，无法从其它机器上连接此 SSDB 服务器。需将ip配置为相应hosts名字或者0.0.0.0 ip地址
	ip: 127.0.0.1
	# 监听端口号
	port: 8888
	# bind to public ip
	#ip: 0.0.0.0
	# format: allow|deny: all|ip_prefix
	# multiple allows or denys is supported
	#deny: all
	#allow: 127.0.0.1
	#allow: 192.168
	# auth password must be at least 32 characters
	#auth: very-strong-password
	#ttl_type expirate type kv|all, default is kv（如果设置为all，所有同名的key均会过期，如果是kv只过期kv类型的数据）
	#ttl_type: all
	#slave_decoder slave decode kv slot|ssdb, default is slot（将官方版本数据往支持slot迁移版本转换时需要）
	#slave_decoder: slot

replication:
	binlog: yes
	# Limit sync speed to *MB/s, -1: no limit
	sync_speed: -1
	slaveof:
		# to identify a master even if it moved(ip, port changed)
		# if set to empty or not defined, ip:port will be used.
		#id: svc_2
		# sync|mirror, default is sync
		#type: sync
		#host: localhost
		#port: 8889

logger:
	level: debug
	output: log.txt
	rotate:
		size: 1000000000

leveldb:
	# in MB
	cache_size: 500
	# in KB
	block_size: 32
	# in MB
	write_buffer_size: 64
	# in MB
	compaction_speed: 1000
	# yes|no
	compression: yes


```