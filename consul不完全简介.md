## 官网：
https://www.consul.io/

### consul有两种运行模式：client和server

## client：
表示consul的client模式，就是客户端模式。是consul节点的一种模式，这种模式下，所有注册到当前节点的服务会被转发到SERVER，本身是不持久化这些信息。

## server:
表示consul的server模式，表明这个consul是个server，这种模式下，功能和CLIENT都一样，唯一不同的是，它会把所有的信息持久化的本地，这样遇到故障，信息是可以被保留的。

## server-leader:
表明这个server是它们的老大，它和其它server不一样的一点是，它需要负责同步注册的信息给其它的SERVER，同时也要负责各个节点的健康监测。


下载解压出来后就是一个执行文件

## 启动命令：

## server：

./consul agent -bootstrap-expect 2 -server -data-dir /data/consul0 -node=cn1 -bind=192.168.1.202 -config-dir /etc/consul.d -enable-script-checks=true -datacenter=dc1

./consul agent -server -data-dir /data/consul0 -node=cn2 -bind=192.168.1.201 -config-dir /etc/consul.d -enable-script-checks=true -datacenter=dc1 -join 192.168.1.202

./consul agent -server -data-dir /data/consul0 -node=cn3 -bind=192.168.1.200 -config-dir /etc/consul.d -enable-script-checks=true -datacenter=dc1 -join 192.168.1.202

### 启动了3个server节点，可以根据自身情况启动单个或者多个

## client：

consul agent -client 192.168.1.198 -data-dir /data/consul0 -node=cn4 -bind=192.168.1.198 -config-dir /etc/consul.d -enable-script-checks=true -datacenter=dc1 -join 192.168.1.202 -ui-dir=/usr/consul/web_ui

### 启动了1个client节点

## 参数解释：

### -bootstrap-expect:集群期望的节点数，只有节点数量达到这个值才会选举leader。

### -server： 运行在server模式

### -data-dir：指定数据目录，其他的节点对于这个目录必须有读的权限

### -node：指定节点的名称

### -bind：为该节点绑定一个地址

### -config-dir：指定配置文件，定义服务的，默认所有一.json结尾的文件都会读

### -enable-script-checks=true：设置检查服务为可用

### -datacenter: 数据中心没名称，

### -join：加入到已有的集群中

### -ui-dir：指定ui的目录，下载地址：https://releases.hashicorp.com/consul/0.8.5/consul_0.8.5_web_ui.zip

# 注意：
通过advertise client才能在WAN上访问consul，否则只能在LAN内访问.所以web ui界面需要在client模式下才能被访问
所以，一般在spring cloud consul中，consul的host对应的是client的地址

单节点使用，同时又想看web ui的话，可以这样启动：

consul agent -server -bootstrap-expect 1 -data-dir /tmp/consul -advertise 120.76.145.187 -client 120.76.145.187 -ui-dir /software/consul-ui






