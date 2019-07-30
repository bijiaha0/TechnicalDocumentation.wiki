```
mkdir centos7
vagrant --help
cd centos7
vagrant init centos/7
vagrant up
登录
vagrant ssh
sudo yum update
exit
vagrant states
vagrant halt
vagrant destroy

安装docker
sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine

sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install docker-ce

sudo systemctl start docker

sudo docker run hello-world


```

## Vagrantfile文件【自动安装docker】
```
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.require_version ">= 1.6.0"

boxes = [
    {
        :name => "docker-host",
        :eth1 => "192.168.205.10",
        :mem => "1024",
        :cpu => "1"
    }
]

Vagrant.configure(2) do |config|

  config.vm.box = "centos/7"
  boxes.each do |opts|
    config.vm.define opts[:name] do |config|
      config.vm.hostname = opts[:name]
      config.vm.provider "vmware_fusion" do |v|
        v.vmx["memsize"] = opts[:mem]
        v.vmx["numvcpus"] = opts[:cpu]
      end
      config.vm.provider "virtualbox" do |v|
        v.customize ["modifyvm", :id, "--memory", opts[:mem]]
        v.customize ["modifyvm", :id, "--cpus", opts[:cpu]]
      end
      config.vm.network :private_network, ip: opts[:eth1]
    end
  end
  config.vm.synced_folder "./labs", "/home/vagrant/labs"
  config.vm.provision "shell", privileged: true, path: "./setup.sh"
end


```
## setup.sh
```
#/bin/sh

# install some tools
sudo yum install -y git vim gcc glibc-static telnet bridge-utils net-tools

# install docker
curl -fsSL get.docker.com -o get-docker.sh
sh get-docker.sh

# start docker service
sudo systemctl start docker

rm -rf get-docker.sh

```

## docker 命令
```
sudo docker image ls

sudo groupadd docker
sudo gpasswd -a vagrant docker
sudo service docker restart
docker pull hello-world
docker run hello-world
docker run -d hello-world   #后台执行
docker build -t hello-world .
docker container ls -a
docker container rm 89
## 列出所有的containerId
docker container ls -aq
docker rm $(docker container ls -aq)
## 把退出的容器删掉
docker rm $(docker container ls -f "status=exited" -q)

docker image ls
## 开启交互式
docker run -it centos
## 退出
exit
container---> image
docker container commit container_name image_name
docker image build
docker exec -it 11a767d3a588 ip a
docker container stop 11a767d3a588

```
## 编译c
```
sudo yum install gcc
sudo yum install glibc
sudo yum install glibc-static
gcc -static hello.c -o hello
```

## DockerFile
```
FROM scratch # 制作base image
FROM centos  # 使用base image
FROM ubuntu:14.04

LABEL maintainer="xiaoquwl@gmail.com"
LABEL version="1.0"
LABEL description="This is decription"

RUN yum update && yum install -y vim \ python-dev

WORKDIR /test  # 如果没有会自动创建test目录
WORKDIR demo
RUN pwd        # 输出结果应该是/test/demo

ADD and COPY
ADD hello /
ADD test.tar.gz / #添加到根目录并解压
WORKDIR /root
ADD hello test/   #/root/test/hello

WORKDIR /root
COPY hello test/   #
大部分情况，COPY优先于ADD！ADD除了COPY还有额外功能（解压）！
添加远程文件/目录请使用curl或者wget！

ENV
ENV MYSQL_VAESION 5.6 #设置常量
RUN apt-get install -y mysql-server="${MYSQL_VAESION}" && rm -rf /var/lib/apt/lists/*  #引用常量

RUN:执行命令并创建新的Image Layer
CMD:设置容器启动后默认执行的命令和参数
ENTRYPOINT:设置容器启动时运行的命令

Shell和Exec格式
Shell格式
RUN apt-get install -y vim
CMD echo "hello docker"
ENTRYPOINT echo "hello docker"
Exec格式
RUN ["apt-get", "install", "-y", "vim"]
CMD ["/bin/echo", "hello docker"]
ENTRYPOINT ["/bin/echo", "hello docker"]

CMD
容器启动时默认执行的命令
如果docker run 指定了其他命令，CMD命令被忽略
如果定义了多个CMD，只有最后一个会执行


ENTRYPOINT
让容器以应用程序或者服务的形式运行
不会被忽略，一定会执行
最佳实践：写一个shell脚本作为entrypoint

```