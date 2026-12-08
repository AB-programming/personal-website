---
external: false
title: 在生产服务器上通过Docker搭建RocketMQ双主双从集群
description: 在生产服务器上通过Docker搭建RocketMQ双主双从集群
date: 2026-12-08
---


## 逻辑理解
拿两台服务器举例，分别为A和B，原理如下图：
![RocketMQ集群原理](/images/2026-12-08/RocketMQ集群原理.png)

各个组件的作用
- NameServer：路由注册中心，告诉客户端“Topic的队列在哪些Broker上”，每台一个互为备份
- Master：负责写入和读取消息，两台各一个，写入负载分摊到两台
- Slave：实时复制Master的数据，交叉放置

## 实际操作
### 一、服务器准备
1、检查内存，每个要跑1个nameServer和2个Broker（1主1从），内存建议8GB以上，官方镜像默认Broker堆内存是8GB，机器内存小可以配置降低。

2、拉取镜像：
```shell
docker pull apache/rocketmq:5.3.3
```
这里以最新的5.3.3版本举例

3、创建目录
```shell
mkdir -p /data/rocketmq/namesrv/logs
mkdir -p /data/rocketmq/broker-master/{conf,store,logs}
mkdir -p /data/rocketmq/broker-slave/{conf,store,logs}
chown -R 3000:3000 /data/rocketmq
```

store是消息数据目录，挂载到宿主机，容易删除后数据不会丢。
容器里运行的RocketMQ的用户uid通常是3000，不chown的话会因为没有写入权限而导致启动失败。

4、放通端口
两台服务器之间、应用服务器到这两台之间，需要互通以下端口

| 端口                    | 用途                              |
| --------------------- | ------------------------------- |
| 9876                  | NameServer                      |
| 10909 / 10911 / 10912 | Master 的 VIP 通道 / 业务端口 / 主从同步端口 |
| 11909 / 11911 / 11912 | Slave 的同上三个端口                   |

### 二、启动NameServer
```shell
docker run -d --name rmqnamesrv --restart always --network host \
  -e JAVA_OPT_EXT="-Xms512m -Xmx512m -Xmn256m" \
  -v /data/rocketmq/namesrv/logs:/home/rocketmq/logs \
  apache/rocketmq:5.3.3 sh mqnamesrv
```
两台都要启动，以上参数解释如下：
- --network host：容器直接使用宿主机网络，这样Broker注册出去就是宿主机IP和端口，不会被Docker内部网络搞乱
- --restart always：服务器重启或容器异常退出后自动拉起
- JAVA_OPT_EXT：限制堆内存，NameServer很轻量，512MB足够
- NameServer本身**无状态、无需配置**，两台之间也不需要互相通信

通过以下命令检查是否成功：
```shell
docker logs rmqnamesrv | tail
# 看到 "The Name Server boot success" 即成功
```

### 三、编写Broker配置文件
这一步最为关键，同一个brokerName下，brokerId=0是Master，brokerId>0是Slave，两台通过相同的brokerName配成主从

服务器A
```properties
# /data/rocketmq/broker-master/conf/broker.conf

brokerClusterName=DefaultCluster
brokerName=broker-a
brokerId=0
brokerRole=SYNC_MASTER
flushDiskType=ASYNC_FLUSH

namesrvAddr=192.168.1.10:9876;192.168.1.11:9876
brokerIP1=192.168.1.10
brokerIP2=192.168.1.10
listenPort=10911

deleteWhen=04
fileReservedTime=72
autoCreateTopicEnable=false
autoCreateSubscriptionGroup=false
aclEnable=true
```

```properties
# /data/rocketmq/broker-slave/conf/broker.conf

brokerClusterName=DefaultCluster
brokerName=broker-b
brokerId=1
brokerRole=SLAVE
flushDiskType=ASYNC_FLUSH

namesrvAddr=192.168.1.10:9876;192.168.1.11:9876
brokerIP1=192.168.1.10
brokerIP2=192.168.1.10
listenPort=11911

deleteWhen=04
fileReservedTime=72
aclEnable=true
```

服务器B
```properties
# /data/rocketmq/broker-master/conf/broker.conf

brokerClusterName=DefaultCluster
brokerName=broker-b
brokerId=0
brokerRole=SYNC_MASTER
flushDiskType=ASYNC_FLUSH

namesrvAddr=192.168.1.10:9876;192.168.1.11:9876
brokerIP1=192.168.1.11
brokerIP2=192.168.1.11
listenPort=10911

deleteWhen=04
fileReservedTime=72
autoCreateTopicEnable=false
autoCreateSubscriptionGroup=false
aclEnable=true
```

```properties
# /data/rocketmq/broker-slave/conf/broker.conf

brokerClusterName=DefaultCluster
brokerName=broker-a
brokerId=1
brokerRole=SLAVE
flushDiskType=ASYNC_FLUSH

namesrvAddr=192.168.1.10:9876;192.168.1.11:9876
brokerIP1=192.168.1.11
brokerIP2=192.168.1.11
listenPort=11911

deleteWhen=04
fileReservedTime=72
aclEnable=true
```

关键配置解释：

| 配置                                  | 含义                                                                      |
| ----------------------------------- | ----------------------------------------------------------------------- |
| `brokerClusterName`                 | **四个 Broker 必须相同**，它们才属于同一个集群                                           |
| `namesrvAddr`                       | **必须写两个地址**。Broker 会向每个 NameServer 都注册，这样两个 NameServer 的路由信息是完整的        |
| `brokerName`                        | 同名即主从：A 上的 Master 和 B 上的 Slave 都叫 `broker-a`                            |
| `brokerRole=SYNC_MASTER`            | 主从**同步复制**：消息写入 Slave 后才给客户端返回成功，Master 突然宕机不丢数据。代价是延迟略高                |
| `flushDiskType=ASYNC_FLUSH`         | 异步刷盘，性能好。配合同步复制，即使进程崩溃数据也已在 Slave 上；若要极致可靠改成 `SYNC_FLUSH`，吞吐会降          |
| `brokerIP1/IP2`                     | Broker 告诉客户端"请连我这个 IP"。**必须填应用服务器能访问到的 IP**，填错会出现"连得上 NameServer 但发送超时" |
| `listenPort`                        | Master 用 10911，Slave 用 11911，同机两个 Broker 端口不能冲突。同步端口自动是 `listenPort+1`  |
| `autoCreateTopicEnable=false`       | 生产环境关闭自动建 Topic，避免写错 Topic 名悄悄创建出垃圾 Topic，也能避免队列只建在一台机器上                |
| `autoCreateSubscriptionGroup=false` | 同理，消费组也需要手动创建（第 7 步）                                                    |
| `aclEnable=true`                    | 开启鉴权，对应你代码里用到的 `rocketmq-acl`                                           |
| `fileReservedTime=72`               | 消息保留 72 小时                                                              |

## 四、编写ACL权限文件
生产环境要进行鉴权，因此要配置ACL权限文件，在A、B两台各创建 `/data/rocketmq/plain_acl.yml`，内容如下，完全一致：
```yaml
globalWhiteRemoteAddresses:
  - 192.168.1.10
  - 192.168.1.11

accounts:
  - accessKey: appAccessKey
    secretKey: 请换成你的强密码
    whiteRemoteAddress:
    admin: false
    defaultTopicPerm: DENY
    defaultGroupPerm: DENY
    topicPerms:
      - 你的Topic名=PUB|SUB
    groupPerms:
      - 你的生产者组名=PUB|SUB
      - 你的消费者组名=SUB
  - accessKey: adminAccessKey
    secretKey: 请换成另一个强密码
    admin: true
```

上述配置解释：
- `globalWhiteRemoteAddresses`：这两台服务器自己的 IP 免鉴权，保证 Broker 之间的主从通信、本机运维命令不被拦。
- `appAccessKey` 给业务服务使用的，只给它需要的 Topic 和组的权限。`secretKey` 至少 6 位，生产建议使用强密码
- `adminAccessKey` 是运维账号，用来 mqadmin 和控制台。
- 之后若需要新增 Topic 或消费组，在这里同步加权限，修改后 Broker 会自动热加载，无需重启

### 五、启动Broker
两台服务器都做，命令相同。

先启动Master
```shell
docker run -d --name rmqbroker-master --restart always --network host \
  -e JAVA_OPT_EXT="-Xms2g -Xmx2g -Xmn1g" \
  -v /data/rocketmq/broker-master/conf/broker.conf:/home/rocketmq/rocketmq-5.3.3/conf/broker.conf \
  -v /data/rocketmq/plain_acl.yml:/home/rocketmq/rocketmq-5.3.3/conf/plain_acl.yml \
  -v /data/rocketmq/broker-master/store:/home/rocketmq/store \
  -v /data/rocketmq/broker-master/logs:/home/rocketmq/logs \
  apache/rocketmq:5.3.3 sh mqbroker -c /home/rocketmq/rocketmq-5.3.3/conf/broker.conf
```

启动Slave
```shell
docker run -d --name rmqbroker-slave --restart always --network host \
  -e JAVA_OPT_EXT="-Xms2g -Xmx2g -Xmn1g" \
  -v /data/rocketmq/broker-slave/conf/broker.conf:/home/rocketmq/rocketmq-5.3.3/conf/broker.conf \
  -v /data/rocketmq/plain_acl.yml:/home/rocketmq/rocketmq-5.3.3/conf/plain_acl.yml \
  -v /data/rocketmq/broker-slave/store:/home/rocketmq/store \
  -v /data/rocketmq/broker-slave/logs:/home/rocketmq/logs \
  apache/rocketmq:5.3.3 sh mqbroker -c /home/rocketmq/rocketmq-5.3.3/conf/broker.conf
```

上述参数解释如下：
- `JAVA_OPT_EXT`：每个 Broker 堆内存 2GB。官方默认 8GB，两个 Broker 加起来 16GB 会把小机器撑爆。最好是按服务器实际内存和消息量调整，留出内存给操作系统页缓存（RocketMQ 靠页缓存提升读写性能）。
- 三个 `-v` 挂载分别是：配置文件、ACL 文件、数据和日志目录。
- 两个容器共用同一个镜像，只是配置文件和数据目录不同，所以**数据互不干扰**。

两台服务器都在启动NameServer之后再启动Broker

检查是否启动成功
```shell
docker logs rmqbroker-master | tail -20
docker logs rmqbroker-slave  | tail -20
# 看到 "boot success" 且没有报错
```

### 六、验证集群是否搭建成功

在任意一台机器上执行：
```shell
docker exec -it rmqbroker-master sh mqadmin clusterList \
  -n "192.168.1.10:9876;192.168.1.11:9876"
```

若显示集群DefaultCluster有下面4行

| BrokerName | BID | 地址                 |
| ---------- | --- | ------------------ |
| broker-a   | 0   | 192.168.1.10:10911 |
| broker-a   | 1   | 192.168.1.11:11911 |
| broker-b   | 0   | 192.168.1.11:10911 |
| broker-b   | 1   | 192.168.1.10:11911 |
如果BID=1的行缺失，说明Slave没连上Master，可以检查防火墙是否放通了10912/11912、brokerName是否对应、brokerIP1是否可达

### 七、创建Topic和消费组
因为上面关闭了自动创建，需要手动创建。

创建Topic
```shell
docker exec -it rmqbroker-master sh mqadmin updateTopic \
  -n "192.168.1.10:9876;192.168.1.11:9876" \
  -c DefaultCluster -t 你的Topic名 -r 8 -w 8 \
  -a +message.type=DELAY
```

参数解释：
- `-c DefaultCluster`：在集群内**所有 Master** 上创建，这样 broker-a 和 broker-b 各有 8 个队列，Producer 才会往两台轮询发。这是实现"负载到两台"的关键。
- `-r 8 -w 8`：读写队列各 8 个。
- `-a +message.type=DELAY`：5.x 服务端会校验 Topic 的消息类型，你发的是延迟消息，所以要声明为 DELAY 类型。**注意：这个 Topic 就只能发延迟消息**，如果同一个 Topic 还要发普通消息，需要在两台 Master 的 `broker.conf` 额外加 `enableMixedMessageType=true`，或者另建一个普通 Topic。
- 如果开了`enableMixedMessageType=true`，就不需要加`-a +message.type=DELAY`参数。

创建消费组
```shell
docker exec -it rmqbroker-master sh mqadmin updateSubGroup \
  -n "192.168.1.10:9876;192.168.1.11:9876" \
  -c DefaultCluster -g 你的消费者组名
```
验证Topic路由：
```shell
docker exec -it rmqbroker-master sh mqadmin topicRoute \
  -n "192.168.1.10:9876;192.168.1.11:9876" -t 你的Topic名
```
应该可以看到  `broker-a` 和 `broker-b` 各有8个读写队列

### 八、上线前测试
1、负载测试，发送100条消息，然后分别看两个Master的写入量：
```shell
docker exec -it rmqbroker-master sh mqadmin brokerStatus \
  -n "192.168.1.10:9876;192.168.1.11:9876" -b 192.168.1.10:10911
docker exec -it rmqbroker-master sh mqadmin brokerStatus \
  -n "192.168.1.10:9876;192.168.1.11:9876" -b 192.168.1.11:10911
```
两台的 `putMessageTimeTotal` 应该都在增长且数量接近

2、当季测试：停掉一台Master容器（ `docker stop rmqbroker-master` ），观察应用：发送自动切到另一台，不报错或只有极短暂的重试。

3、恢复测试：重新启动后，确认clusterList恢复4个实例
