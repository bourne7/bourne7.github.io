# Docker 笔记
2019-12-08

## 使用访问令牌登录 Docker

如果登录需要代理，先设置环境变量。

```bash
export HTTP_PROXY=http://127.0.0.1:7777 
export HTTPS_PROXY=http://127.0.0.1:7777
```

执行登录命令，在密码提示出现后输入个人访问令牌。

```bash
docker login -u bourne7
```

认证信息可在 `~/.docker/config.json` 的 `auths` 中查看，其中 `auth` 字段使用 Base64 编码。

## Docker 拉取镜像设置代理

docker pull 和 docker build/run 的方式不一样

docker pull 的代理被 systemd 接管，所以需要设置 systemd

### 创建 systemd 配置文件

```bash
sudo mkdir /etc/systemd/system/docker.service.d
sudo vim /etc/systemd/system/docker.service.d/http-proxy.conf
```

在 `http-proxy.conf` 中添加以下配置。

```ini
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7777"
Environment="HTTPS_PROXY=http://127.0.0.1:7777"
```

### 重新加载配置并重启 Docker

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

可以通过 `sudo systemctl show --property=Environment docker` 查看设置的环境变量。

## Docker 容器内部代理

建议使用

发布代理端口：

```bash
docker run -p 1080:1080 .....
```

设置代理环境变量：

```bash
export ALL_PROXY='socks5://127.0.0.1:1080'
```

如果遇到了基础镜像引入的外部的一些找不到来源的环境变量，就可以手动覆盖

```yaml
version: '3'

services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: always
    ports:
      - "3000:8080"
    environment:
      - HF_HUB_OFFLINE=1
      - OLLAMA_BASE_URL=http://127.0.0.1:11434
      - http_proxy=
      - HTTP_PROXY=
      - https_proxy=
      - HTTPS_PROXY=
      - no_proxy=
      - NO_PROXY=
    volumes:
      - ./data:/app/backend/data
```

后来找到了是这个引起的。这个是在每次容器被构建的时候被注入的。不建议使用这个设定，比较隐蔽。 配置文件是 `~/.docker/config.json`。

```json
{
    "proxies": {
        "default": {
            "httpProxy": "http://127.0.0.1:7777",
            "httpsProxy": "http://127.0.0.1:7777",
            "noProxy": "*.test.example.com,.example.org,127.0.0.0/8"
        }
    }
}
```
