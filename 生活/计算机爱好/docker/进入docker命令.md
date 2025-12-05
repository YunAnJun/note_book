
#docker  

在很多时候需要进入docker内部来调试程序，这时候就需要进入docker的命令了

命令为docker exec,使用方法是:

```
docker exec -it DOCKER_NAME /bin/sh
```

其中DOCKER_NAME可以是指定docker的name或者id
可以使用docker ps命令查看。

