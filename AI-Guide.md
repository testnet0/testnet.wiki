## 配置教程

修改目录下的`.env`文件，需要修改`GPT_KEY`和`GPT_HOST`，GPT_KEY通过ChatGPT 官方申请即可；
```
GPT_ENABLE=true
GPT_KEY=sk-xxx (你的APIkey)
GPT_HOST=https://api.openai.com
```
![image](https://github.com/user-attachments/assets/4d218d02-b301-46ed-b40c-f04e8a9c8a26)

然后重启服务端：
```
docker compose up -d testnet-server
```
- 如果你的服务器在国外，那么`GPT_HOST`可以直接使用 `https://api.openai.com`

- 如果你是国内服务器，可以自己搭建。具体参考下面文档：
![image](https://github.com/user-attachments/assets/3a5943c8-5826-43b0-a218-6d47aba5cff7)
