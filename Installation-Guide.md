# 选择安装方式
根据实际情况选择安装方式
## 一、Linux或者Mac
一键安装 ， 推荐新手使用：
* 推荐操作系统：Centos、Ubuntu、Debian （不推荐使用kali系统，可能出现报错）
* 推荐配置：单独安装服务端  内存：2G+
* 安装服务端和客户端   内存：4G+

安装命令：
```bash
git clone https://github.com/testnet0/testnet.git
cd testnet && bash build.sh
```
1、4G及以下推荐开启swap，查看是否开启swap命令：
free -m
这里不为0说明已经开启开启，如果没有开启swap 自行搜索如何开启swap功能
![image](https://github.com/user-attachments/assets/495bbf40-9666-4045-9d64-0e7b9c4c85fd)

## 二、Windows安装：
参考手动安装

## 三、手动安装 : 
如果你熟悉命令行操作，可以手动启动环境
### 1、下载项目
```
git clone https://github.com/testnet0/testnet.git && cd testnet
```
### 2、创建.env文件
文件内容如下,替换成你自己的redis和MySQL密码,TESTNET_API_TOKEN自行配置：
```
IMAGE_PREFIX=registry.cn-hangzhou.aliyuncs.com/testnet0
REDIS_PASSWORD=xxxx
MYSQL_PASSWORD=xxxx
TESTNET_API_TOKEN=xxxx
SUBNET_PREFIX=172.16.1
GPT_ENABLE=false
GPT_KEY=xxx
GPT_HOST=https://api.openai.com
```
### 3、创建文件夹（Windows可以跳过）
```
mkdir es_data
chmod 777 ./es_data
```
### 4、启动服务端
```
docker compose up -d
```
## 三、多节点部署
如果需要部署多个节点，参考:
[分布式部署](https://github.com/testnet0/testnet/wiki/distributed-deployment)