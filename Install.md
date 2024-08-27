## 推荐配置
- **单独安装服务端**：内存 2GB 以上
- **安装服务端和客户端**：内存 4GB 以上

如果内存为 4GB 及以下，建议开启 `swap`。可以使用以下命令检查 `swap` 是否已开启：
```bash
    free -m
```
如果输出中 `swap` 值不为 0，说明已开启。如果没有开启，请自行搜索如何启用 `swap`。

## 软件依赖
- `Docker` 20.10.14 版本以上
- `Docker compose` 2.0.0 版本以上


## 推荐操作系统
- `CentOS`
- `Ubuntu`
- `Debian`

不推荐使用 `Kali`，可能出现报错。

## 报错解决
*如果在安装过程中遇到报错，请先查看 [常见报错解决文档](FAQ)。*
# 安装步骤
根据您的实际需求，选择以下适合的安装方式：
## Linux或Mac系统一键安装
1. 打开终端，执行以下命令来克隆项目并运行安装脚本：
    ```bash
    git clone https://github.com/testnet0/testnet.git
    cd testnet && bash build.sh
    ```
2. 安装完成后，请耐心等待 2 分钟，以便服务启动。

---
## Windows系统或手动安装

如果系统为Windows或者熟悉命令行操作，可以选择手动安装。步骤如下：

### 1. 下载项目

```bash
git clone https://github.com/testnet0/testnet.git && cd testnet
```
2. 创建 .env 文件
创建 .env 文件，并替换以下内容为您的 Redis 和 MySQL 密码：
```bash
IMAGE_PREFIX=registry.cn-hangzhou.aliyuncs.com/testnet0
REDIS_PASSWORD=xxxx
MYSQL_PASSWORD=xxxx
TESTNET_API_TOKEN=xxxx
SUBNET_PREFIX=172.16.1
GPT_ENABLE=false
GPT_KEY=xxx
GPT_HOST=https://api.openai.com
```
3. 创建文件夹（Windows 用户可以跳过）
```bash
mkdir es_data
chmod 777 ./es_data
```
4. 启动服务端
```bash
docker compose up -d
```

## 访问控制台

安装完成后，使用浏览器访问以下地址：

`https://<您的服务器IP>:8099`

### 默认账号密码
- **安全测试账号**: `TestNet/TestNet123@`
- **管理员账号**: `admin/123456`

**重要提示**：登录成功后，请务必立即修改默认密码以确保系统安全。

### 注意事项
- 如果您在首次安装后打开页面时，验证码未加载且提示网络错误，说明后端服务尚未完全启动。请稍等片刻后再尝试登录。
