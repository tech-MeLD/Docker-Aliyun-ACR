# Docker-Aliyun-ACR

解决国内服务器在 Docker 部署时直接拉取 GitHub 代码各种依赖报错问题。

方案：使用 GitHub Actions 负责构建镜像，构建完成后再把镜像推送到阿里云 ACR，服务器上只需执行 `docker compose pull` 和 `docker compose up -d`。这样，ACR 只负责提供国内拉取速度，不再承担构建排障。

# 一、配置 GitHub Actions

## 1. 在阿里云 ACR 中创建命名空间与镜像仓库

创建一个命名空间

![](pic/file-20260413111651056.png)

在命名空间中创建自己的镜像仓库

![](pic/file-20260413111838519.png)

选择本地仓库完成创建

![](pic/file-20260413111957906.png)

## 2. 记录 ACR 这些 Secrets

在阿里云后台打开 ACR 个人实例，记录对应的 `ACR_REGISTRY`、`ACR_USERNAME`、`ACR_PASSWORD`

- `ACR_REGISTRY`：

![](pic/file-20260413111609563.png)

- `ACR_USERNAME`：

![](pic/file-20260413111609559.png)

- `ACR_PASSWORD`：设置密码作为访问凭证

![](pic/file-20260413111609557.png)

## 3. 在 GitHub Actions 中配置这些 secrets

打开 GitHub 仓库的设置选项，配置 `ACR_REGISTRY`、`ACR_USERNAME`、`ACR_PASSWORD`，这样就配置成功了

![](pic/file-20260413112348574.png)

# 二、服务器拉取 ACR 镜像

你可以在仓库中查看拉取的镜像版本和基本信息

如果你的 docker 项目部署在服务器中，你需要打开服务器对应的项目目录中，键入如下指令拉取 ACR 镜像仓库：

```
docker login --username <你的ACR用户名> <你的ACR仓库地址>

export API_IMAGE=镜像仓库地址/你的命名空间/你的镜像仓库名:latest

docker compose pull xxx
docker compose up -d xxx
```

具体指令你可以查看镜像仓库内的基本信息

![](pic/file-20260413113619693.png)

