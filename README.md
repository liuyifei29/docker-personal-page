# 一、项目说明：

用纯 HTML 写一个个人简介页，完成一次完整的部署练习：

1. 把代码上传到 GitHub；
2. 自己写 Dockerfile，构建镜像并运行；
3. 说明为什么选这个镜像仓库、命名空间和版本；
4. 用 Compose 起两个容器，理解它们如何通信。

# 二、运行方式：

## 1.单容器运行:

```
(1)cd 项目目录 eg:cd "C:\Users\Lenovo\Desktop\个人主页 Docker 部署实践"
```

```
(2)docker build -t my-homepage .
```

```
(3)docker run -d -p 12312:80 --name my-homepage-container my-homepage
```

```
(4)docker ps (查看正在运行的容器)
```

最后浏览器访问 http://localhost:12312

## 2.双容器运行：

ps:因为同一个端口一次只能给一个容器，如果不删除旧容器，会导致端口冲突(冲突的是宿主机端口)

要先停掉或删除上一个容器:容器还在、端口释放:docker stop my-homepage-container

删除容器:docker rm -f my-homepage-container

```
(1)docker compose up -d (用Compose一次启动两个容器)
```

```
(2)docker compose ps(查看正在运行的容器)
```

最后浏览器访问 http://localhost:12312

# 三、关于任务三的问题：

## 1.需要哪些指令，每一行分别做什么：

(1)FROM nginx:1.27-alpine 以nginx镜像为基础

(2)COPY index.html /usr/share/nginx/html/index.html 把本地的index.html复制进容器的网页根目录，因为nginx默认从这个目录找网页

(3)EXPOSE 80 声明"这个容器内部监听80端口"，请求来了就去网页目录找index.html返回

(4)CMD ["nginx", "-g", "daemon off;"] 容器启动后运行nginx，并让它在前台运行，这样容器不会立刻退出

## 2.为什么选nginx 作为基础镜像？页面文件应该放进容器里的哪个目录？

nginx 轻量、稳定、专门用来提供静态网页服务，配置简单、使用广泛，适合托管纯 HTML 页面。

页面文件应该放进/usr/share/nginx/html/目录，这是nginx默认的网页根目录

## 3.EXPOSE声明的端口只是说明这个容器内部使用 80 端口，它不会真的把端口开放给外部；运行时把端口映射到宿主机才是真正把宿主机的 12312 端口映射到容器的 80 端口，使外部可以通过localhost:12312访问容器

## 4.不行 COPY指令只在docker build构建镜像时执行，之后修改宿主机上的index.html，已经生成的镜像和容器里的文件不会自动更新。只重启容器仍然使用旧镜像里的旧文件，所以必须重新docker build生成新镜像，再用新镜像启动新容器才能看到改动

## 5.ENV用于在镜像中设置环境变量

### 如何指定？

(1)在Dockerfile里用ENV:(写进镜像)ENV 名字=值

(2)运行时用-e传入:docker run -e APP_ENV=dev my-image(覆盖默认值)

(3)在 Compose 文件里配置:environment:- APP_ENV=dev

当同一个镜像要在不同场合用不同配置时，例如数据库地址、监听端口、时区、语言环境等。这样同一份镜像可以在不同环境用不同的值，避免把配置硬编码进代码或镜像

# 四、关于任务四的问题：

选择nginx:1.27-alpine这个镜像，镜像仓库是library/nginx，版本固定为 1.27

理由：所做页面是纯静态 HTML，nginx 不需要额外依赖，选alpine体积最小、构建和拉取最快，官方的library/nginx可信度高、文档全、更新稳定，也避免第三方镜像的额外改动带来的不确定性

## 1.nginx:1.27-alpine：是固定版本，主版本锁死在 1.27，保证任何时候构建结果一致

nginx:latest：latest是浮动标签，永远指向当前最新版本

后缀代表基于不同的底层系统；

alpine：基于Alpine Linux，约10MB，使用musl libc，体积最小、拉取和构建最快

slim：Debian 精简版，约40MB，去掉非必要组件

Debian 完整版（Debian 12 代号 bookworm），约100MB 以上，体积最大但兼容性最好

## 2.library/nginx：

Docker:官方维护的镜像，由官方团队维护，更新及时、来源可信、文档齐全、使用最广

bitnami/nginx：由Bitnami公司维护的第三方镜像，通常带默认的安全加固和额外配置，但维护策略、更新节奏和信任链与官方不同

# 五、关于任务五的问题：

1. Compose是用一个docker-compose.yml文件定义和管理多个容器的工具

好处：一条docker compose up -d就能按配置启动所有服务，不用逐个敲docker run；配置集中在一个文件里，便于版本管理和复用；自动为服务创建同一个网络，服务之间能用服务名互相访问；docker compose down可一次性清理所有容器和网络

2. 用services:定义web和proxy两个服务

web用build:根据Dockerfile构建镜像，存放页面，不发布端口

proxy用nginx:1.27-alpine镜像，通过ports: - "12312:80"对外发布端口

只有 proxy 需要发布端口

3. proxy的nginx配置里写proxy_pass http://web:80，其中web是Compose里的服务名。Docker内置DNS会把服务名解析成对应容器的IP，所以不用发布端口

4. Compose会为项目自动创建一个默认的bridge网桥网络,web和proxy都加入这个网络。Docker内置DNS维护"服务名 → 容器 IP"的映射，容器之间直接用服务名当域名访问（如web、proxy）。IP可能变化，但服务名稳定。

5. 不能。depends_on只保证启动顺序（先启动 web 再启动 proxy）,不保证 web 内部服务已经就绪。

![运行截图](result.png)
