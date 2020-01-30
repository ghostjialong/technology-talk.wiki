k8s 启动失败 error while starting: cannot list Stacks from compose.docker.com/v1beta1 api server

stack 是构成特定环境中的service 集合, 它是自动部署多个相互关联的服务的简便方法，而无需单独定义每个服务。 stack file 是一种yaml 格式的文件，类似于docker-compose.yml 文件，它定义了一个或多个服务，并定义了服务的环境变量、部署标签、容器数量以及相关的环境特定配置等。

Jialongs-MacBook-Pro:bigdata jialongwang$ kubectl api-versions| grep compose
compose.docker.com/v1alpha3
compose.docker.com/v1beta1
compose.docker.com/v1beta2

docker stack ls
kubectl create namespace compose