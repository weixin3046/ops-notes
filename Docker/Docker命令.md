# Docker 命令

## 镜像管理

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker search` | 搜索镜像 | `docker search nginx` |
| `docker pull` | 拉取镜像 | `docker pull nginx:latest` |
| `docker images` | 查看本地镜像 | `docker images`；`docker images -a` |
| `docker rmi` | 删除镜像 | `docker rmi nginx`；`docker rmi -f 镜像ID` 强制删除 |
| `docker tag` | 给镜像打标签 | `docker tag nginx myrepo/nginx:v1` |
| `docker push` | 推送镜像到仓库 | `docker push myrepo/nginx:v1` |
| `docker build` | 构建镜像 | `docker build -t myapp:v1 .` |
| `docker save` / `load` | 导出 / 导入镜像 | `docker save -o nginx.tar nginx`；`docker load -i nginx.tar` |
| `docker history` | 查看镜像构建历史 | `docker history nginx` |

## 容器生命周期

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker run` | 创建并启动容器 | `docker run -d --name web -p 80:80 nginx` |
| `docker start` / `stop` | 启动 / 停止容器 | `docker start web`；`docker stop web` |
| `docker restart` | 重启容器 | `docker restart web` |
| `docker rm` | 删除容器 | `docker rm web`；`docker rm -f web` 强制删除运行中的容器 |
| `docker ps` | 查看容器 | `docker ps` 运行中；`docker ps -a` 全部 |

### `docker run` 常用参数

| 参数 | 说明 | 示例 |
| --- | --- | --- |
| `-d` | 后台运行 | `docker run -d nginx` |
| `--name` | 指定容器名 | `--name web` |
| `-p` | 端口映射（宿主机:容器） | `-p 8080:80` |
| `-v` | 挂载目录（宿主机:容器） | `-v /data:/usr/share/nginx/html` |
| `-e` | 设置环境变量 | `-e MYSQL_ROOT_PASSWORD=123456` |
| `--restart` | 重启策略 | `--restart always` |
| `--network` | 指定网络 | `--network mynet` |
| `-it` | 交互式 + 终端 | `docker run -it ubuntu /bin/bash` |
| `--rm` | 退出后自动删除容器 | `docker run --rm ubuntu echo hi` |

## 容器操作与调试

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker exec` | 进入运行中的容器执行命令 | `docker exec -it web /bin/bash` |
| `docker logs` | 查看容器日志 | `docker logs web`；`docker logs -f --tail 100 web` 实时跟踪 |
| `docker inspect` | 查看容器/镜像详细信息 | `docker inspect web` |
| `docker top` | 查看容器内进程 | `docker top web` |
| `docker stats` | 查看资源占用 | `docker stats` |
| `docker cp` | 容器与宿主机互拷文件 | `docker cp web:/etc/nginx/nginx.conf .`；`docker cp a.txt web:/tmp/` |
| `docker port` | 查看端口映射 | `docker port web` |
| `docker diff` | 查看容器文件变动 | `docker diff web` |
| `docker commit` | 容器打包为镜像 | `docker commit web mynginx:v2` |

## 网络管理

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker network ls` | 查看网络 | `docker network ls` |
| `docker network create` | 创建网络 | `docker network create mynet` |
| `docker network inspect` | 查看网络详情 | `docker network inspect mynet` |
| `docker network connect` | 容器接入网络 | `docker network connect mynet web` |
| `docker network rm` | 删除网络 | `docker network rm mynet` |

## 数据卷管理

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker volume ls` | 查看数据卷 | `docker volume ls` |
| `docker volume create` | 创建数据卷 | `docker volume create mydata` |
| `docker volume inspect` | 查看数据卷详情 | `docker volume inspect mydata` |
| `docker volume rm` | 删除数据卷 | `docker volume rm mydata` |

## Docker Compose

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker compose up` | 启动服务 | `docker compose up -d` 后台启动 |
| `docker compose down` | 停止并删除 | `docker compose down`；加 `-v` 连数据卷一起删 |
| `docker compose ps` | 查看服务状态 | `docker compose ps` |
| `docker compose logs` | 查看日志 | `docker compose logs -f 服务名` |
| `docker compose build` | 重新构建镜像 | `docker compose build` |
| `docker compose restart` | 重启服务 | `docker compose restart 服务名` |
| `docker compose exec` | 进入服务容器 | `docker compose exec web bash` |

配置文件默认为 `docker-compose.yml`。

## 清理与系统

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `docker system df` | 查看磁盘占用 | `docker system df` |
| `docker system prune` | 清理停止的容器、悬空镜像、无用网络 | `docker system prune` |
| `docker system prune -a` | 深度清理（含未使用镜像） | `docker system prune -a` 慎用 |
| `docker container prune` | 只清理停止的容器 | `docker container prune` |
| `docker image prune` | 只清理悬空镜像 | `docker image prune` |
| `docker info` | 查看 Docker 系统信息 | `docker info` |
| `docker version` | 查看版本 | `docker version` |

## 常用组合示例

```bash
# 后台运行 Nginx 并映射 8080 端口
docker run -d --name web -p 8080:80 --restart always nginx

# 运行 MySQL 并挂载数据
docker run -d --name mysql -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -v mysql_data:/var/lib/mysql \
  mysql:8

# 一键删除所有停止的容器
docker rm $(docker ps -aq)

# 查看某容器 IP
docker inspect -f '{{.NetworkSettings.IPAddress}}' web
```
