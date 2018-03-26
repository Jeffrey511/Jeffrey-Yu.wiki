Docker 软件包已经包括在默认的 CentOS-Extras 软件源里。因此想要安装 docker，只需要运行下面的 yum 命令：

yum install docker-io -y
直接yum安装，安装成功后查看版本
docker -v
启动docker
service docker start
设置开机启动
chkconfig docker on
配置 Docker


因为国内访问 Docker Hub 较慢, 可以使用腾讯云提供的国内镜像源, 加速访问 Docker Hub

依次执行以下命令
echo "OPTIONS='--registry-mirror=https://mirror.ccs.tencentyun.com'" >> /etc/sysconfig/docker
systemctl daemon-reload
service docker restart


下载一个官方的 CentOS 镜像到本地
docker pull centos
下载好的镜像就会出现在镜像列表里
docker images
运行容器


生成一个centos镜像为模板的容器，并使用bash shell
docker run -it centos /bin/bash
#[root@(一串 hash Id)] 形式, 这说明已经成功进入了CentOS容器


@docker容器的基本操作


docker [命令名] --help 查看命令介绍
docker run 创建并启动一个容器，在run后面加上-d参数，则会创建一个守护式容器在后台运行。
docker ps -a 查看已经创建的容器
docker ps -s 查看已经启动的容器
docker start con_name 启动容器名为con_name的容器
docker stop con_name 停止容器名为con_name的容器
docker rm con_name 删除容器名为con_name的容器
docker rename old_name new_name 重命名一个容器
docker attach con_name 将终端附着到正在运行的容器名为con_name的容器的终端上面去，前提是创建该容器时指定了相应的sh
执行这个命令后，按下回车键，会进入容器的命令行Shell中。
docker logs con_name 获取容器名为con_name的容器日志
docker inspect 查看容器的详细信息
docker top con_name 查看容器名为con_name的容器内部的进程
docker exec 可以用来在容器中运行一个进程



docker images
docker search xx(neo4j)
查询
docker pull neo4j
拉取最新的版本
docker run centos:latest /bin/echo "hello world";
在启动的容器里执行命令；
docker run -d centos:latest /bin/sh -c "while true; do echo hello world; sleep 1;done"
后台启动容器，输出为一长串字符
docker run -it centos:latest /bin/bash
参数-i -t 实现容器对话能力；
docker logs 4433e7279287/youthful_keller container id/容器名//查看某容器标准输出
docker stop //停止某容器
docker ps  //查看在运容器
docker ps -a  //获取容器id
exit/ctrl+D 退出容器



@python连接到graph数据库
from py2neo import Graph
graph = Graph()  ##neo4j默认URI



remote_graph = Graph("http://remotehost.com:6789/db/data/")  ##更改URI

ps -aux #显示使用内存的进程
ps -ef  #显示所有进程
top    #查看内存使用说明（shift+m 按照排名）
q      退出top命令


mkdir -p /data/simple_docker  
在/data目录下创建simple_docker 文件夹
exit
退出容器
docker commit -m="备注" 你的CONTAINER_ID 你的IMAGE
保存镜像