# Docker常用命令小结

**遇事不决，`docker 帮助 --help`**

## 镜像命令（images）

`docker images --help` #查看帮助命令

```shell
#可选项
Options:
  -a, --all             Show all images (default hides intermediate images)
      --digests         Show digests
  -f, --filter filter   Filter output based on conditions provided
      --format string   Format output using a custom template:
      --no-trunc        Don't truncate output
  -q, --quiet           Only show image IDs
```

`docker images [可选项]` #查看所有本地的主机上的镜像

```shell
root@VM-8-5-ubuntu:~# docker images
REPOSITORY              TAG       IMAGE ID       CREATED        SIZE
local-website-inspect   latest    df204975ad29   13 days ago    246MB
wz                      latest    fa76528d33c6   7 weeks ago    291MB
mysql                   8.0       e1d66a2a0aa1   4 months ago   573MB
#解释
REPOSITORY  镜像的仓库源
TAG 		镜像的标签	
IMAGE ID    镜像的ID标识
CREATED 	镜像的创建时间
SIZE 		镜像的大小
```

`docker pull 镜像名:tag` 下载镜像

![image-20231213141924617](C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20231213141924617.png)



`docker rmi [可选参数] [镜像名字]` 删除镜像

```shell
root@VM-8-5-ubuntu:~# docker rmi --help
Usage:  docker rmi [OPTIONS] IMAGE [IMAGE...]
Remove one or more images
Options:
  -f, --force      Force removal of the image
      --no-prune   Do not delete untagged parents
#删除全部镜像
docker rmi -f $(docker images -aq)
```



## 容器命令（container）

**说明：有了镜像才能创建容器，一个镜像可以创建多个容器。**

***以下命令在容器外使用***

`docker run [可选参数] [镜像名字或ID]` 新建容器并运行一个命令

```shell
#参数说明
--name "Name"	容器名字
-d				容器以后台方式运行
-it				以交互式运行容器，进入容器
-p				指定容器端口 大写-P随机端口
	-p 主机端口:容器端口 （映射）
-v				挂载数据卷
```

`docker ps [可选参数]` 列出当前运行的容器

```shell
-a		列出所有容器
-q		列出当前运行的容器ID
root@VM-8-5-ubuntu:~# docker ps
CONTAINER ID			IMAGE			COMMAND   				CREATED   			STATUS					PORTS   			NAMES 
8051b28a1288   local-website-inspect   "docker-entrypoint.s…"   13 days ago   
	Up 13 days   0.0.0.0:3001->3000/tcp, :::3001->3000/tcp    local-website-inspect-1
e074ced91cf8   		mysql:8.0   	"docker-entrypoint.s…"   	2 weeks ago   
Up 13 days   3306/tcp, 33060/tcp, 0.0.0.0:9907->4406/tcp, :::9907->4406/tcp   local-db-1
```

`docker rm [可选参数] [容器ID]` 删除容器

```shell
#参数说明
Options:
  -f, --force     Force the removal of a running container (uses SIGKILL)
  -l, --link      Remove the specified link
  -v, --volumes   Remove anonymous volumes associated with the container
#删除所有容器
docker rm -f $(docker ps -aq)
```

***以下命令在容器内使用***

`exit` 直接停止并退出容器

`ctrl + p + q` 退出容器但不停止

`docker start/restart/stop/kill [容器ID]` 启动、重启、停止、强制停止容器

`docker attach [容器ID]`  进入容器，退出容器后容器停止

`docker exec -it [容器ID] /bin/bash`  进入容器，退出容器后容器不停止

