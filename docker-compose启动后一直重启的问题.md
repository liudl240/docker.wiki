# **现象：**
* docker-compose up -d 启动CONTAINER后STATUS一直为重启
* docker run -td IMAGES-ID 可以启动
---
# **解决方法一**
>通过docker-compose.yml文件实现
* docker-compose.yml文件中添加 _tty:true_
```
services:
  broker1: 
    image: quotes:0.1.3
    container_name: broker1
    ports:
      - "19011:22"
    volumes:
        - /lib64:/lib64
    volumes:
        - /mnt/Quotes:/mnt/Quotes
    command: /bin/bash
    tty: true
    restart: always
```
---
# 解决方法二
> 通过修改Dockerfile文件实现
* 通过修改Dockerfile文件
```

```
## 参考文档
[参考文档](https://www.cnblogs.com/boshen-hzb/p/6472003.html "docker 无限重启")