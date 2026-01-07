# Docker && Docker-compose 入门教学



## 视频地址

【1 小时教你学会 Docker Docker-compose】https://www.bilibili.com/video/BV16M4y1H7aH?vd_source=887022ce9c03d70322502faa96236b46



![image-20251110130527827](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20251110130527827.png)

![image-20251110130407681](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20251110130407681.png)





### 创建一个命令

```bash
docker run -d --name {image_name} -p {宿主机端口:容器端口} {image:version} 

`eg: `
docker run -d --name nginx_test -p 8080:80 nginx:latest
```

*注释*：

- `-d 	`          代表后台运行

- `—name`	指定容器名称

- `-p`	       指定端口映射，宿主机端口：容器端口
- `nginx  `     代表容器镜像名



###  查看运行的容器

```bash
docker ps
```

*注释*

- `-a`               查看所有状态的容器



### 删除容器

```bash
docker rm -f {容器名/容器id}
```



### 查看服务器存在的镜像

```bash
docker images
```



### 删除服务器已存在的镜像

````bash
docker rmi redis:latest
````



### 容器的重启

```bash
docker start nginx_test
docker stop nginx_test
docker restart nginx_test
```



### 进入到容器内

```bash
docker exec -it nginx_test bash
```



## 如何将容器内数据持久化存储

 

### 目录挂载

```bash
docker run -d --name nginx_test -p 8080:80 -v /data/nginx:/opt/nginx/html nginx
注释
-v   目录挂载，  宿主机目录:容器的目录
```



## 自己构建一个镜像



```bash
vi dockerfile
```

![image-20251123004256950](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20251123004256950.png)

 

### 构建镜像

```bash
docker build -t nginx:v1 . 

注释：
-t	指定镜像名称
.	dockerfile在当前目录
```



## 容器编排 docker-compose 是什么

![image-20251123005233267](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20251123005233267.png)

 ![image-20251123012804856](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20251123012804856.png)
