# 如何制作docker 镜像

* [多看Dockerfile](https://hub.docker.com/ "dockerhub")
* [docs Dockerfile](https://docs.docker.com/engine/reference/commandline/build/ "基础知识")
* [dockerFile](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/ "最佳实现")

---
## dockerfile文件解析
```
FROM ubuntu:15.04                      #从ubuntu版本15.04的基础上开始构建

COPY . /opt                            #添加当前目录中的所有文件(非.dockerignore提及的文件以及目录)到构建完成后的容器的/opt目录中

RUN  yum -y install mariadb            #构建时候执行的命令 

CMD  ["echo "1"],["/bin/bash"]         #容器启动默认运行的命令会给docker run -g 参数覆盖

ENTRYPOINT ["echo "1"],["/bin/bash"]   #容器启动默认运行的命令不会docker run -g 参数覆盖

EXPOSE 25 110                          #需要外网暴露的端口

ADD  <src>... <dest>                   #往dcoker中加入文件，<dest>一定要为绝对路径,目录错误则使用/结尾

ENV  <key> <value>                     #ENV   TZ "Asia/Shanghai",例如修改时区，修改PATH  

WORKDIR /path/to/workdir               #工作的目录，默认进入的目录

VOLUME ["/mnt"]                        #挂载点，挂载本地的/mnt，到容器的/mnt上

USER user：group                       #以什么用户运行

MAINTAINER james.liu <ybooks240@gmail.com> #一些信息



ONBUILD RUN yum -y install net-tools   #别人用这个包构建的时候会执行


```
---
## 如何调用dockerfile文件来构建docker镜像
* 在Dockerfile文件所在的目录下：
```
docker build -t IMAGES-NAME:VERSION .
docker build -t IMAGES-NAME:VERSION -t IMAGES-NAME:latest .
```
* 不再Dockerfile文件所在的目录下调用Dockerfile：
```
docker build -t IMAGES-NAME:VERSION -f /path/to/a/Dockerfile .
```
---
```
Options:
      --add-host list              Add a custom host-to-IP mapping (host:ip)
      --build-arg list             Set build-time variables
      --cache-from stringSlice     Images to consider as cache sources
      --cgroup-parent string       Optional parent cgroup for the container
      --compress                   Compress the build context using gzip
      --cpu-period int             Limit the CPU CFS (Completely Fair Scheduler) period
      --cpu-quota int              Limit the CPU CFS (Completely Fair Scheduler) quota
  -c, --cpu-shares int             CPU shares (relative weight)
      --cpuset-cpus string         CPUs in which to allow execution (0-3, 0,1)
      --cpuset-mems string         MEMs in which to allow execution (0-3, 0,1)
      --disable-content-trust      Skip image verification (default true)
  -f, --file string                Name of the Dockerfile (Default is 'PATH/Dockerfile')
      --force-rm                   Always remove intermediate containers
      --help                       Print usage
      --iidfile string             Write the image ID to the file
      --isolation string           Container isolation technology
      --label list                 Set metadata for an image
  -m, --memory bytes               Memory limit
      --memory-swap bytes          Swap limit equal to memory plus swap: '-1' to enable unlimited swap
      --network string             Set the networking mode for the RUN instructions during build (default "default")
      --no-cache                   Do not use cache when building the image
      --pull                       Always attempt to pull a newer version of the image
  -q, --quiet                      Suppress the build output and print image ID on success
      --rm                         Remove intermediate containers after a successful build (default true)
      --security-opt stringSlice   Security options
      --shm-size bytes             Size of /dev/shm
  -t, --tag list                   Name and optionally a tag in the 'name:tag' format
      --target string              Set the target build stage to build.
      --ulimit ulimit              Ulimit options (default [])
```
* [build 参考文档](https://docs.docker.com/engine/reference/commandline/build/ "官网")