今天总结的主要问题是关于GPU的。因为LLM是使用GPU计算的，所以运行环境的GPU一定要能够支持计算。

这里开发环境使用MBP，Intel Iris显卡，这个是不被Nvidia CUDA支持的。支持列表参考：

https://developer.nvidia.com/cuda-gpus

或者查询自己的显卡类型，然后问ChatGPT。

所以，我在AWS上开了有GPU的EC2服务器。

建议选择EC2的类型P3类型的。G5类型理论上也可以，但是是ARM架构的，这里就选P3.2xlarge做为实验使用。

而操作系统可以选择Ubuntu，或者Centos。因为AWS Linux安装Nvidia一系列的软件没有成功，Nvidia的安装包对Ubuntu和Centos比较友好。

数据硬盘大小>50G，因为LLM模型将近14G，而Adapter的模型将近5G；考虑之后测试训练流程，所以选择了60G gp3硬盘。

Nvidia CUDA等软件的安装，参考如下文章：

https://zhuanlan.zhihu.com/p/79059379

CUDA检查一下版本，11.7以下可能会有奇怪的bug。找不到GPU之类的。

执行测试的命令，写在Makefile里：

```

```



