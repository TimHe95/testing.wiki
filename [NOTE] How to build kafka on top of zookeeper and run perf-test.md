# **一、准备docker环境** #

### 1.建立docker网络，名字默认为foo，若要修改，则后面的yml也要对应修改 ###
```
#!bash

docker network create foo
```
### 2.然后编辑docker-compose.yml文件，内容如下。需要修改其中的主机被挂载目录名（volumes内容） ###

```
#!yml

zookeeper1:
    image: 'registry.aliyuncs.com/acs-sample/zookeeper:3.4.8'
    container_name: zookeeper1
    net: foo
    environment:
        - SERVER_ID=1
        - ADDITIONAL_ZOOKEEPER_1=server.1=0.0.0.0:2888:3888
        - ADDITIONAL_ZOOKEEPER_2=server.2=zookeeper2:2888:3888 
        - ADDITIONAL_ZOOKEEPER_3=server.3=zookeeper3:2888:3888
	- KAFKA_HOME=/opt/kafka
    volumes:
        - /Users/hhc/docker-share/zkcluster-0.8.0/kafka1:/opt/kafka
zookeeper2:
    image: 'registry.aliyuncs.com/acs-sample/zookeeper:3.4.8'
    container_name: zookeeper2
    net: foo
    environment:
        - SERVER_ID=2
        - ADDITIONAL_ZOOKEEPER_1=server.1=zookeeper1:2888:3888
        - ADDITIONAL_ZOOKEEPER_2=server.2=0.0.0.0:2888:3888 
        - ADDITIONAL_ZOOKEEPER_3=server.3=zookeeper3:2888:3888
	- KAFKA_HOME=/opt/kafka
    volumes:
        - /Users/hhc/docker-share/zkcluster-0.8.0/kafka2:/opt/kafka
zookeeper3:
    image: 'registry.aliyuncs.com/acs-sample/zookeeper:3.4.8'
    container_name: zookeeper3
    net: foo
    environment:
        - SERVER_ID=3
        - ADDITIONAL_ZOOKEEPER_1=server.1=zookeeper1:2888:3888
        - ADDITIONAL_ZOOKEEPER_2=server.2=zookeeper2:2888:3888 
        - ADDITIONAL_ZOOKEEPER_3=server.3=0.0.0.0:2888:3888
	- KAFKA_HOME=/opt/kafka
    volumes:
        - /Users/hhc/docker-share/zkcluster-0.8.0/kafka3:/opt/kafka
```
### 3.然后运行以构建docker集群： ###

```
#!bash

docker-compose up -d
```
[参考链接](https://www.jianshu.com/p/2217cfed29d7)
# **二、本docker已经是zookeeper集群，因此直接检验zookeeper是否安装成功** #
### 1.首先进入其中一台docker主机，开启三台主机的zookeeper ###

```
#!bash

/opt/zookeeper/bin/zkServer.sh start
```
其实这一步在本环境中**不需要执行**因为启动docker会自动启动zk，若执行也无妨

### 2.查看是否都开启成功，出现Mode:follower或是Mode:leader则代表成功。若是standalone则失败 ###

```
#!bash

/opt/zookeeper/bin/zkServer.sh status
```
若出现status：leader或者follower则证明成功，若为standalone则是失败。

# **三、kafka安装与配置** #
### 1.官网下载[binary](http://kafka.apache.org/downloads)，下载后的文件夹命名为yml中挂载的目录名，并放在指定位置 ###

### 2.进入docker，在后台开启3台主机kafka程序 ###

```
#!bash

.$KAFKA_HOME/bin/kafka-server-start.sh -daemon $KAFKA_HOME/config/server.properties
```
低版本的kafka（如0.8.0）使用
```
#!bash

.$KAFKA_HOME/bin/kafka-server-start.sh $KAFKA_HOME/config/server.properties &
```
### 3.检查是否构建成功 ###

```
#!bash

./opt/zookeeper/bin/zkCli.sh
```
进入zk的客户端交互界面，可以查看当前有几个brocker在线：
```
#!bash

ls /broker/ids
```
返回的是在线的brocker的id号列表，应有三个。**quit**命令退出
### 4.在其中一台主机创建topic：3重备份，3个分区 ###

```
#!bash

.$KAFKA_HOME/bin/kafka-topics.sh --create --zookeeper zookeeper1:2181,zookeeper2:2181,zookeeper3:2181 --replication-factor 3 --partitions 3 --topic my-replicated-topic-1
```
低版本使用

```
#!bash

.$KAFKA_HOME/bin/kafka-create-topic.sh --zookeeper zookeeper1:2181,zookeeper2:2181,zookeeper3:2181 --replica 3 --partition 3 --topic my-replicated-topic-1
```
### 5.查看创建的topic信息 ###
```
#!bash

.$KAFKA_HOME/bin/kafka-topics.sh --describe --zookeeper zookeeper3:2181 --topic my-replicated-topic-1
```
低版本使用
```
#!bash

.$KAFKA_HOME/bin/kafka-list-topic.sh --zookeeper zookeeper3:2181
```
### 6.删除topic ###
```
#!bash

.$KAFKA_HOME/bin/kafka-topics.sh  --delete --zookeeper zookeeper3:2181 --topic my-replicated-topic-1
```
低版本使用
```
#!bash

.$KAFKA_HOME/bin/kafka-delete-topic.sh --zookeeper zookeeper3:2181 --topic my-replicated-topic-1
```
### 7.收发消息测试是否安装成功 ###
（1）发消息，命令中--broker-list可以指定任意个zookeeper

```
#!bash

.$KAFKA_HOME/bin/kafka-console-producer.sh --broker-list zookeeper2:9092 --topic my-replicated-topic-1
```
然后随意输入一些字符，回车。Ctrl+c结束输入

（2）收消息，命令中--zookeeper可以指定任意个zookeeper

```
#!bash

.$KAFKA_HOME/bin/kafka-console-consumer.sh --zookeeper zookeeper1:2181 --from-beginning --topic my-replicated-topic-1
```
如果正确的话可以接受到刚才的输入

> 注意，上述除了开启kafka服务的命令是需要在每台docker主机上执行，**其余命令都可以在任意docker主机上执行**，指定zookeeper时，也可以任意指定任意多个，否则证明集群安装失败。

# **四、运行性能测试** #

### 测试producer的性能，性能指标：吞吐量 ###
```
#!bash

.$KAFKA_HOME/bin/kafka-run-class.sh org.apache.kafka.tools.ProducerPerformance --topic my-replicated-topic-1 --num-records 1000000 --record-size 1024 --producer-props bootstrap.servers=zookeeper1:9092,zookeeper2:9092,zookeeper3:9092 --throughput 100000 --print-metrics
```
旧版使用

```
#!bash

.$KAFKA_HOME/bin/kafka-producer-perf-test.sh --topic my-replicated-topic-1 --num-records 1000000 --record-size 1024 --producer-props bootstrap.servers=zookeeper1:9092,zookeeper2:9092,zookeeper3:9092 --throughput 100000 --print-metrics
```
* --num-records producer发送的消息总数量
* --record-size 每条消息的大小（B）
* --throughput 吞吐量 尽量设置大，超过系统最大吞吐量