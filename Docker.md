docker-compose up -d            拉取
docker stop $(docker ps -a -q)  停止所有容器
docker rm $(docker ps -aq)      删除所有容器
docker ps                       查看容器
ss -tnlp|grep 8080              查看端口
docker images                   查看镜像
docker rmi                      删除镜像
/var/lib/docker/containers      容器日志路径
