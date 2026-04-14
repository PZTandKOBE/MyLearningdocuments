## **明确概念**

Dockerfile 是拿来构建自定义镜像的，并没有直接生成容器。只是可以在运行镜像时运行容器而已。
做容器编排以部署环境，是使用 docker-compose.yml 文件进行的，里面可能会需要用到 Dockerfile 。

## **总结**

Dockerfile是用来构建镜像的，若是想使用这个镜像的话还需要使用docker run命令来运行这个镜像，从而生成运行一个容器。
docker-compose.yml是用来编排项目的，里面包含使用各种镜像创建的容器服务，使用的镜像可以是网络上的，也可以是根据使用Dockerfile文件来生成的镜像，相当于是把上一步的这个工作给做了。

> docker-compose.yml使用的镜像可以是网络上的，具体是这样的，优先使用本地存在的镜像，本地没有的话才会从 Docker Hub网站上下载，若想直接使用私有仓库镜像，则需要事先从私有仓库镜像给拉取到本地才行

## Dockerfile

把每一层修改、安装、构建、操作的命令都写入一个脚本，用这个脚本来构建、定制镜像，这个脚本就是 Dockerfile。

Dockerfile 部分指令：

```dockerfile
// FROM 指定基础镜像
FROM nginx

// RUN 执行命令。每一条 RUN 都会生成一层，一个需求尽量使用&&，这样就减少了 RUN ，即减少了分层
RUN echo '<h1>Hello, Docker!</h1>' > /usr/share/nginx/html/index.html
RUN yum update && yum install -y vim python-dev

// COPY: 源路径下的 package.json 复制到新一层的镜像路径/usr/src/app
COPY package.json /usr/src/app/

// WORKDIR 指定工作目录。指定下层工作的目录为容器内的/data,尽量使用绝对目录
WORKDIR /data

// ADD 添加，ADD能自动解压文件。以下例子最终 hello 在/data/test 下
WORKDIR /data
ADD hello test/ 

// COPY 拷贝  与ADD类似，只是不能解压缩文件。
WORKDIR /DATA
COPY hello test/

// CMD 执行命令
CMD ["python", "app.py"]

// ENV 设置环境变量 定义 NAME=Happy Feet,那么之后就可以使用 $NAME 来执行了 
ENV VERSION=1.0 DEBUG=on NAME="Happy Feet" // VOLUMES挂载

// EXPOSE 端口暴露 
EXPOSE <端口1> [<端口2>...]

```

## docker-compose

docker-compose 是官方开源项目，负责实现对 Docker 容器集群的快速编排，部署分布式应用。通过一个单独的 docker-compose.yml 模板文件（YAML 格式）来定义一组相关联的应用容器为一个项目（project）

安装docker-compose（Linux服务器）：

```shell
$ sudo curl -L https://github.com/docker/compose/releases/download/1.26.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose

// 测试 docker-compose
$ docker-compose --version
```

一般使用步骤：

1、创建一个空目录。
2、定义 Dockerfile，方便迁移到任何地方
3、编写 docker-compose.yml 文件
4、在该目录下运行 docker-compose up 启动服务

docker-compse.yml具体的配置demo：

```dockerfile
version : '3'                                      #compose文件版本支持特定的Docker版本
services:                                          #本工程的服务配置列表
 
  docker-compose-demo:                             #服务名，自定义
    container_name: docker-compose-container-demo  #容器名
 
    build:                                         #基于Dockerfile文件构建镜像时使用的属性
      context: .                                   #代表当前目录，也可以指定绝对路径[/path/test/Dockerfile]或相对路径[../test/Dockerfile]，尽量放在当前目录，便于管理
      dockerfile: Dockerfile-demo                  #指定Dockerfile文件名
    ports:                                         
      - "5555:6666"                                #指定宿主机端口映射到本容器的端口
    volumes:                                        
      - .:/tmp                        
             #目录挂载
    depends_on:                                    #本服务启动，依赖于mysql，也就是mysql优先于docker-compose-demo启动
      - mysql
 
    restart: always                                #是否随docker服务启动重启
    networks:                                      #加入指定网络
      - my-network                                 #自定义的网络名
    environment:                                   #设置容器的环境变量
      - TZ=Asia/Shanghai                           #这里设置容器的时区为亚洲上海，也就解决了容器通过compose编排启动的时区问题
 
  mysql:                                           #服务名，自定义
    container_name: docker-compose-mysql-demo      #容器名
    image: mysql:5.7                               #指定基于mysql:5.7镜像为基础镜像来构建镜像。ports:
      - "33061:3306"
    command: [                                           #使用command可以覆盖容器启动后默认执行的命令
            '--character-set-server=utf8mb4',            #设置数据库表的数据集
            '--collation-server=utf8mb4_unicode_ci',     #设置数据库表的数据集
            '--default-time-zone=+8:00'                  #设置mysql数据库的时区问题
    ]
    environment:           
      MYSQL_DATABASE: swapping                            #设置初始的数据库名
      MYSQL_ROOT_PASSWORD: 398023                         #设置root连接密码
      MYSQL_ROOT_HOST: '%'
    restart: always
    networks:
      - my-network
networks:                        
  my-network:                                             #自定义的网络
```

