# Sub Web Modify Custom

基于 [youshandefeiyang/sub-web-modify](https://github.com/youshandefeiyang/sub-web-modify) 的自定义订阅转换前端。

当前版本内置了自建后端入口和 `ACL4SSR_Online_Full_Custom.ini` 规则选项。自定义规则由 [hanliwy/ACL4SSR](https://github.com/hanliwy/ACL4SSR) 提供。

## 功能

- 前端默认后端配置为 `http://198.46.200.153:15051`
- 远程配置中提供“我的全分组自定义版”
- 自定义 ACL4SSR 规则包含香港、日本、美国、狮城和其他节点分组
- `♻️ 自动选择` 对这些地区组自动测速
- 提供香港、日本、美国、狮城的具体节点手动选择组
- 提供 `🐙 GitHub` 和 `🔎 Google` 策略组
- GitHub 和 Google 的域名规则分别指向对应策略组

## Ubuntu 24.04 部署

前端容器使用本项目源码自行构建。后端 `subconverter` 需要单独运行，并对前端生成的订阅链接提供转换服务。

### 安装 Docker

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin git
sudo systemctl enable --now docker
```

### 克隆项目并启动前端

```bash
git clone https://github.com/hanliwy/sub-web-modify-custom.git
cd sub-web-modify-custom
docker compose up -d --build
```

默认监听：

```text
http://服务器IP:18080/
```

查看状态：

```bash
docker compose ps
curl -I http://127.0.0.1:18080/
```

### 配置自建后端

默认后端地址在 `.env` 中配置：

```dotenv
VUE_APP_SUBCONVERTER_DEFAULT_BACKEND = "http://198.46.200.153:15051"
```

部署到其他服务器时，修改为自己的后端地址，然后重新编译：

```bash
sed -i 's#http://198.46.200.153:15051#http://你的服务器IP:15051#' .env
docker compose up -d --build
```

后端接口可用以下命令检查：

```bash
curl http://服务器IP:15051/version
```

应返回 `subconverter` 版本信息。

### 修改端口

编辑 `docker-compose.yml`：

```yaml
ports:
  - "18080:80"
```

例如改成宿主机 `8080` 端口：

```yaml
ports:
  - "8080:80"
```

然后重新启动：

```bash
docker compose up -d --build
```

### 更新项目

```bash
git pull --ff-only
docker compose up -d --build
```

## 规则地址

自定义规则 Raw 地址：

```text
https://raw.githubusercontent.com/hanliwy/ACL4SSR/main/Clash/config/ACL4SSR_Online_Full_Custom.ini
```

规则仓库中的 `GitHub.list` 和 `Google.list` 分别提供 GitHub、Google 域名规则。

## 目录说明

```text
Dockerfile          前端多阶段构建文件
docker-compose.yml  本地编译并启动前端
.env                构建时后端地址配置
src/                Vue 前端源码
```

## 注意

如果修改 `.env` 或前端源码，必须重新执行：

```bash
docker compose up -d --build
```

浏览器显示旧页面时执行强制刷新。
