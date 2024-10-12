# 常见报错解决

## 一、安装过程报错

<details>
<summary>安装过程提示：提示 [TestNet] Docker 服务工作异常</summary>

这种情况可能是 Docker 环境问题，建议手动安装 Docker以及Docker compose。
</details>
<details>
<summary>安装工具或者 git clone 报错</summary>

![image](https://github.com/user-attachments/assets/8526cd01-e5a4-45b0-8c4f-438476d14c5a)

出现这种情况是因为 GitHub 无法访问，需要自行替换 GitHub 链接。可以使用以下加速地址：

- [https://gh-proxy.com/](https://gh-proxy.com/)
- [https://mirror.ghproxy.com/](https://mirror.ghproxy.com/)

例如，这个工具安装失败，可以替换`节点管理-节点工具`中的 GitHub 链接。
![image](https://github.com/user-attachments/assets/cb6a74c6-9542-49bb-8a95-afa71c3e4c51)

同理，在国外机器上运行 `pip` 时，可能需要去掉：
```bash
-i https://mirrors.aliyun.com/pypi/simple/
```
</details>
<details>
<summary>Kali 系统启动报错</summary>

![image](https://github.com/user-attachments/assets/27273e51-44a9-4efe-9e22-5602de510bf2)

在 /etc/systemd/system/ 或者 /usr/lib/systemd/system/ 目录中找到 docker.service 文件，并在 ExecStart=/usr/bin/dockerd 后面添加以下参数：
```
--default-ulimit nofile=65536:65536
```
然后重启 Docker 使其生效：
```bash
systemctl daemon-reload
systemctl restart docker
```
</details>
<details>
<summary>安装过程提示：ERROR: Invalid interpolation format for "testnet" option</summary>

```
/usr/bin/docker-compose:6: DeprecationWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html
from pkg_resources import load_entry_point
ERROR: Invalid interpolation format for "testnet" option in service "networks": "${SUBNET_PREFIX:?SUBNET_PREFIX required}.1"
```
这个报错是因为您的 Docker 版本过低，可以通过升级到 Docker 20.10.14 版本以上解决。

</details>
<details>
<summary>启动报错 Permission denied</summary>

![468bb886cf3fe968317530553fde868](https://github.com/user-attachments/assets/9ed5ba2e-9302-4df1-9219-45dff2eb21f5)

因为Centos开启了selinux，关闭selinux即可
</details>
<details>
<summary>安装过程提示：Temporary failure resolving 'mirrors.aliyun.com'</summary>

执行命令：
```
cd /etc/docker
touch daemon.json
```
然后将如下的内容放入daemon.json里面
```
{                                                                          
    "dns": ["8.8.8.8", "114.114.114.114"]                                                                           
}
```   
重启docker
```
systemctl restart docker
```
</details>
<details>
<summary>安装后验证码无法显示</summary>

1. 如果是首次安装，验证码无法显示，稍等2-3分钟，即可显示。
2. 如果等待后验证码仍然无法显示，请尝试如下操作：
执行docker compose logs -f 或者 docker-compose logs -f 观察日志，看是否有ERROR报错，
如果有，请根据报错信息在文档中查询解决方案。
</details>

## 二、运行脚本报错
<details>
<summary>运行脚本报错的排查思路</summary>

首先找到工作流管理-任务列表

#### 一、点击展开，查看日志

![image](https://github.com/user-attachments/assets/0d3678c9-3c69-429d-9fb6-e19b455abd95)
#### 二、找到运行的命令，复制
![image](https://github.com/user-attachments/assets/690f406b-051b-43e6-9762-678ac48e496d)
#### 三、进入容器
```
docker exec -it testnet-client /bin/bash
```
#### 四、执行命令，观察报错

#### 五、观察报错，比如如下说明依赖没有正确安装，需要手动安装：
![image](https://github.com/user-attachments/assets/8777e5f2-165d-4c57-9655-ee3cb585fb2d)
```
pip3 install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/
```
![image](https://github.com/user-attachments/assets/aff324a2-04f7-426c-a956-d9d3cd94b6c0)

</details>


