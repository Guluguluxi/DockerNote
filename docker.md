# Docker

### 镜像管理命令

镜像是一切容器的基础，是只读的模板。

| 命令             | 描述                           | 常用示例                                  |
| :--------------- | :----------------------------- | :---------------------------------------- |
| `docker build`   | 从 Dockerfile 构建镜像         | `docker build -t my-app .`                |
| `docker pull`    | 从注册中心拉取镜像             | `docker pull nginx:latest`                |
| `docker push`    | 将镜像推送到注册中心           | `docker push my-username/my-app`          |
| `docker images`  | 列出本地所有镜像               | `docker images` 或 `docker image ls`      |
| `docker rmi`     | 删除一个或多个本地镜像         | `docker rmi my-app`                       |
| `docker tag`     | 给镜像打标签                   | `docker tag my-app:latest my-app:v1.0`    |
| `docker history` | 查看镜像的构建历史（分层信息） | `docker history nginx`                    |
| `docker save`    | 将镜像保存为 tar 归档文件      | `docker save -o my-app.tar my-app:latest` |
| `docker load`    | 从 tar 归档文件加载镜像        | `docker load -i my-app.tar`               |
| `docker inspect` | 查看镜像的详细信息（元数据）   | `docker inspect nginx`                    |

------

### 容器生命周期管理命令

容器是镜像的运行实例。

| 命令             | 描述                                     | 常用示例                                       |
| :--------------- | :--------------------------------------- | :--------------------------------------------- |
| `docker run`     | **最重要**：从镜像创建并启动一个新容器   | `docker run -d -p 80:80 --name my-nginx nginx` |
| `docker create`  | 创建一个容器但不启动它                   | `docker create --name my-nginx nginx`          |
| `docker start`   | 启动一个已停止的容器                     | `docker start my-nginx`                        |
| `docker stop`    | **优雅地**停止一个运行中的容器           | `docker stop my-nginx`                         |
| `docker restart` | 重启容器                                 | `docker restart my-nginx`                      |
| `docker kill`    | **强制**立即停止一个容器（发送 SIGKILL） | `docker kill my-nginx`                         |
| `docker pause`   | 暂停容器内的所有进程                     | `docker pause my-nginx`                        |
| `docker unpause` | 恢复容器内被暂停的进程                   | `docker unpause my-nginx`                      |
| `docker rm`      | 删除一个已停止的容器                     | `docker rm my-nginx`                           |
| `docker update`  | 动态更新容器的配置（如内存、CPU）        | `docker update --memory 512m my-nginx`         |

------

### 容器信息查看与交互命令

用于查看容器状态、日志或进入容器内部。

| 命令             | 描述                                              | 常用示例                             |
| :--------------- | :------------------------------------------------ | :----------------------------------- |
| `docker ps`      | 列出正在运行的容器                                | `docker ps`                          |
| `docker ps -a`   | 列出所有容器（包括已停止的）                      | `docker ps -a`                       |
| `docker logs`    | 获取容器的日志                                    | `docker logs my-nginx`               |
| `docker logs -f` | **实时跟踪**（Follow）容器日志                    | `docker logs -f my-nginx`            |
| `docker exec`    | **最重要**：在运行中的容器内执行命令              | `docker exec -it my-nginx /bin/bash` |
| `docker attach`  | 附加到正在运行的容器（查看其输入输出流）          | `docker attach my-nginx`（不常用）   |
| `docker inspect` | 查看容器/镜像的详细配置和状态信息                 | `docker inspect my-nginx`            |
| `docker top`     | 查看容器内运行的进程                              | `docker top my-nginx`                |
| `docker stats`   | **动态显示**所有容器的资源使用情况（CPU、内存等） | `docker stats`                       |
| `docker diff`    | 检查容器文件系统相对于其镜像的更改                | `docker diff my-nginx`               |
| `docker port`    | 查看容器的端口映射情况                            | `docker port my-nginx`               |
| `docker wait`    | 阻塞直到容器停止，然后输出其退出代码              | `docker wait my-nginx`               |

------

### 网络管理命令

管理 Docker 的网络（桥接、覆盖网络等）。

| 命令                        | 描述                     | 常用示例                                    |
| :-------------------------- | :----------------------- | :------------------------------------------ |
| `docker network ls`         | 列出所有 Docker 网络     | `docker network ls`                         |
| `docker network create`     | 创建一个新的网络         | `docker network create my-net`              |
| `docker network connect`    | 将容器连接到指定网络     | `docker network connect my-net my-nginx`    |
| `docker network disconnect` | 断开容器与指定网络的连接 | `docker network disconnect my-net my-nginx` |
| `docker network inspect`    | 查看网络的详细信息       | `docker network inspect bridge`             |
| `docker network rm`         | 删除一个网络             | `docker network rm my-net`                  |
| `docker network prune`      | 删除所有未使用的网络     | `docker network prune`                      |

------

### 数据卷管理命令

管理持久化数据和数据共享。

| 命令                    | 描述                   | 常用示例                       |
| :---------------------- | :--------------------- | :----------------------------- |
| `docker volume ls`      | 列出所有数据卷         | `docker volume ls`             |
| `docker volume create`  | 创建一个数据卷         | `docker volume create my-vol`  |
| `docker volume inspect` | 查看数据卷的详细信息   | `docker volume inspect my-vol` |
| `docker volume rm`      | 删除一个数据卷         | `docker volume rm my-vol`      |
| `docker volume prune`   | 删除所有未使用的数据卷 | `docker volume prune`          |

------

### 系统与清理命令

管理 Docker 守护进程本身和清理资源。

| 命令                     | 描述                                                         | 常用示例                             |
| :----------------------- | :----------------------------------------------------------- | :----------------------------------- |
| `docker system df`       | 查看 Docker 磁盘使用情况（镜像、容器、卷）                   | `docker system df`                   |
| `docker system prune`    | **强力清理**：删除所有未使用的资源（停止的容器、无用的网络、构建缓存等） | `docker system prune`                |
| `docker system prune -a` | **更强力清理**：额外删除所有未被容器使用的镜像               | `docker system prune -a`（谨慎使用） |
| `docker version`         | 显示 Docker 客户端和服务器端的版本信息                       | `docker version`                     |
| `docker info`            | 显示 Docker 系统的详细信息（容器、镜像数量、存储驱动等）     | `docker info`                        |
| `docker events`          | 从 Docker 服务器获取实时事件                                 | `docker events`                      |

------

### Docker Compose 命令（用于多容器应用）

虽然 `docker-compose` 是一个独立的工具，但它与 Docker 紧密相关，用于定义和运行多容器应用。

| 命令                   | 描述                                               | 常用示例                                          |
| :--------------------- | :------------------------------------------------- | :------------------------------------------------ |
| `docker compose up`    | 创建并启动所有在 `docker-compose.yml` 中定义的服务 | `docker compose up -d`（后台运行）                |
| `docker compose down`  | 停止并移除所有容器、网络等                         | `docker compose down`                             |
| `docker compose ps`    | 列出 Compose 项目中的所有容器                      | `docker compose ps`                               |
| `docker compose logs`  | 查看所有服务的日志                                 | `docker compose logs -f web`（跟踪 web 服务日志） |
| `docker compose exec`  | 在 Compose 服务的容器中执行命令                    | `docker compose exec db psql -U user`             |
| `docker compose build` | 构建或重新构建 Compose 服务中定义的镜像            | `docker compose build`                            |

### 数据卷

#### 初识

+ 数据卷是宿主机中的一个目录或文件

+ 当容器目录和数据卷目录绑定后，对方的修改会立即同步

+ 一个数据卷可以被多个容器同时挂载

+ 一个容器也可以被挂载多个数据卷

作用：

+ 容器数据持久化

+ 外部机器和容器间接通信

+ 容器挂载了同一个数据卷，可以进行数据交换

配置数据卷：（目录使用正斜杠或者双反斜杠）

docker run -v 主机目录:容器目录 镜像名称

docker run --mount type=bind,source=主机目录,target=容器目录 镜像名称

注意：

1、如果目录不存在则会自动创建

2、可以挂载多个数据卷

#### 数据卷容器

没看懂有什么用

## DockerFile

### 镜像原理

![image-20251112180040131](C:\Users\sy\实习教训\docker.assets\image-20251112180040131.png)

![image-20251113091310028](C:\Users\sy\实习教训\docker.assets\image-20251113091310028.png)

![image-20251113091412093](C:\Users\sy\实习教训\docker.assets\image-20251113091412093.png)

![image-20251113093804097](C:\Users\sy\实习教训\docker.assets\image-20251113093804097.png)

### Dockerfile 书写格式

- 每条指令都必须是大写字母开头。

- 指令后面可以跟随一个或多个参数。

- 指令按照它们在 Dockerfile 中的顺序执行。

- Dockerfile 的第一行通常是一个 `FROM` 指令，指定基础镜像。

- `#` 开头的行是注释。

  

### 常用DockerFile命令

```
FROM: 指定基础镜像。
RUN: 容器创建时执行命令并创建新的镜像层。
COPY: 将文件从宿主机复制到容器中。
WORKDIR: 设置工作目录。
CMD: 容器启动时执行的命令。
EXPOSE: 声明容器将监听的端口。
ENV: 设置环境变量。
```

##### 指令详解

| Dockerfile 指令 | 作用                                     | 格式                                                         | 说明                                                         |
| --------------- | ---------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| FROM            | 指定基础镜像。                           | FROM <image_name>:\<tag>                                     |                                                              |
| LABEL           | 添加镜像的元数据，使用键值对的形式。     |                                                              |                                                              |
| RUN             | 在镜像构建过程中执行命令。               | RUN \<command>                                               | 每次执行 `RUN` 指令都会创建一个新的镜像层。                  |
| CMD             | 指定容器创建时的默认命令。（可以被覆盖） | CMD ["\<command>", "\<param1>", "\<param2>"]                 | 如果在运行容器时指定了其他命令，`CMD` 中的命令将被覆盖。     |
| ENTRYPOINT      | 设置容器创建时的主要命令。（不可被覆盖） | ENTRYPOINT ["\<command>", "\<param1>", "\<param2>"]          | `ENTRYPOINT` 用于设置容器启动时运行的入口程序。与 `CMD` 不同，`ENTRYPOINT` 不会被命令行参数覆盖，但可以通过 `--entrypoint` 选项覆盖。 |
| EXPOSE          | 声明容器运行时监听的特定网络端口。       | EXPOSE \<port>                                               | `EXPOSE` 声明了容器运行时监听的端口，但不会实际暴露端口。要暴露端口，需要在运行容器时使用 `-p` 参数。 |
| ENV             | 在容器内部设置环境变量。                 | ENV \<key>=\<value>                                          | 这些变量在容器运行时可以被应用程序使用                       |
| ADD             | 将文件、目录或远程URL复制到镜像中。      | ADD  \<src> \<dest>                                          | 如果 `<src>` 是本地文件或目录，其行为与 `COPY` 相同。        |
| COPY            | 将文件或目录从宿主机复制到镜像中。       | COPY  \<src> \<dest>                                         | `<src>` 是宿主机路径，`<dest>` 是镜像路径。                  |
| WORKDIR         | 设置工作目录                             | WORKDIR  \<path>                                             | `WORKDIR` 指定了后续指令（如 `COPY`、`RUN` 等）的工作目录。如果指定的目录不存在，Docker 会自动创建它 |
| ARG             | 定义构建参数                             | ARG \<key>[=<default_value>]                                 | 这些参数可以在构建镜像时通过 `--build-arg` 选项传递值        |
| VOLUME          | 声明一个挂载卷                           | VOLUME \<path>                                               | `VOLUME` 指令声明了一个挂载卷，用于持久化数据。挂载卷可以在容器之间共享和重用 |
| USER            | 切换用户                                 | USER \<username>                                             | `USER` 指令用于切换用户，后续指令将以该用户的身份执行        |
| HEALTHCHECK     | 定义容器的健康检查命令                   | HEALTHCHECK --interval=\<interval> --timeout=\<timeout> --start-period=\<start-period> --retries=\<retries> CMD \<command> | `HEALTHCHECK` 指令用于定义容器的健康检查命令，Docker 会定期执行该命令来检查容器是否健康 |
| SHELL           |                                          |                                                              | 覆盖Docker中默认的shell，用于RUN、CMD和ENTRYPOINT指令。      |
| ONBUILD         |                                          |                                                              | 当该镜像被用作另一个构建过程的基础时，添加触发器。           |
| STOPSIGNAL      |                                          |                                                              | 设置发送给容器以退出的系统调用信号。                         |





### 常见流程

1. 选择基础镜像(FROM)
2. 设置维护者信息(LABEL)
3. 环境变量设置(ENV)
4. 复制应用代码(COPY或ADD)
5. 安装依赖(RUN)
6. 配置工作目录(WORKDIR)
7. 编译应用(RUN)
8. 暴露端口(EXPOSE)
9. 运行时命令(CMD或ENTRYPOINT)

例：

```dockerfile
# 使用支持Java 25的基础镜像（目前可能需要使用早期访问版或自定义镜像）
FROM openjdk:25-ea-22-jdk-slim

#创建容器时执行创建目录命令
RUN mkdir -p /app

# 设置工作目录
WORKDIR /app

# 复制JAR文件到容器中
ADD target/*.jar ./

# 暴露Spring Boot默认端口
EXPOSE 8080

# 设置JVM参数，当出现内存问题或需要性能优化时，才需要显式设置JVM参数
ENV JAVA_OPTS="-Xmx512m -Xms256m"

# 启动应用
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

```dockerfile
#指定基础镜像，从私有镜像仓库 xxxx 拉取镜像
#镜像名称：public/alpine-jdk-11
#镜像标签：1
FROM xxxx/public/alpine-jdk-11:1

#表明镜像作者|维护者
MAINTAINER sy

#创建容器时执行创建目录命令
RUN mkdir -p /sy/app

#设置工作目录，后续的命令都会在这个目录下执行
WORKDIR /sy/app

#设置环境变量，model是控制应用运行的模式，比如开发，测试，生产
ENV MODEL 0

#将文件添加到镜像中
ADD ./target/*.tar.gz ./

```

编写完dockerFile文件后，要构建镜像后运行容器

**构建镜像时要在项目文件所在目录进行cmd**，不然找不到dockerFile文件，从而导致构建失败。

```dockerfile
#构建镜像
docker build -t 镜像名:版本号 .
#运行Docker容器
docker run -d -p 外面的端口:容器项目的端口 --name 容器名 镜像名:版本号
```





### 在idea中使用docker

1.添加一个DockerFile配置

![image-20251016100904301](C:\Users\sy\实习教训\docker.assets\image-20251016100904301.png)

2.指定DockerFile构建镜像和容器配置

![image-20251016101148955](C:\Users\sy\实习教训\docker.assets\image-20251016101148955.png)

"Run Maven Goal"点击后，会弹出一个小窗口 ，用来输入要执行的maven命令，这里输入clean package -U -DskipTests，表示每次在构建镜像之前，都会将当前工程清理掉并且重新编译构建

![image-20251017164824910](C:\Users\sy\实习教训\docker.assets\image-20251017164824910.png)

3.运行DockerFile配置

![image-20251016101227401](C:\Users\sy\实习教训\docker.assets\image-20251016101227401.png)

