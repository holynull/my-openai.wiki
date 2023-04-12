之前Adapter在AWS上的支持GPU的服务器上安装测试成功。

## 关于`CUDA out of memory`

之前安装Adapter后，运行测试脚本，出现了`CUDA out of memory`的提示。这个问题需要详细分析一下执行的脚本。如下：

```
TARGET_FOLDER=/home/ubuntu/LLaMA-
ADAPTER_PATH=/home/ubuntu/LLaMA-Adapter/llama_adapter_len10_layer30_release.pth
MODEL_SIZE=7B
test:
	torchrun --nproc_per_node 1 example.py --ckpt_dir $(TARGET_FOLDER)$(MODEL_SIZE) --tokenizer_path $(TARGET_FOLDER)$(MODEL_SIZE)/tokenizer.model --adapter_path $(ADAPTER_PATH) 
```
我把最初的脚本写到Makefile中，用make执行。

`torchrun`是`Pytorch`命令行工具。`--nproc_per_node 1`是这个命令的参数，表示每个节点的GPU个数。

`example.py`是要执行的脚本。而后面的参数都是这个脚本的参数。

`CUDA out of memory`错误ChatGPT的解决方案中，在代码或者参数设置层面上，可操作的就是将`max_batch_size`修改小一些。

`max_batch_size`这个参数其实是`example.py`这个脚本的参数。

所以，脚本被修改成：

```
TARGET_FOLDER=/home/ubuntu/LLaMA-
ADAPTER_PATH=/home/ubuntu/LLaMA-Adapter/llama_adapter_len10_layer30_release.pth
MODEL_SIZE=7B
MAX_BATCH_SIZE=9
test:
	torchrun --nproc_per_node 1 example.py --ckpt_dir $(TARGET_FOLDER)$(MODEL_SIZE) --tokenizer_path $(TARGET_FOLDER)$(MODEL_SIZE)/tokenizer.model --adapter_path $(ADAPTER_PATH) --max_batch_size $(MAX_BATCH_SIZE)
```

这里为什么`max_batch_size`改成`9`？是因为服务器只有1个24G GPU，`example.py`中默认的值是32，改成16后，也没有解决问题。最后改成2后，报一个Assert错误`AssertError(9,2)`。所以，最小值应该是9。

## 关于Adapter的没有提供训练code问题

因为`example.py`是一个通过用户输入`prompt`，模型给出`completion`的例子。而项目中，没有给出train或者fine-tuning的例子。

README中关于Training，说会尽快推出training code，所以现在还没有training code。

> We will release the training code soon...

而Alapaca是提供了`generation_instruction.py`和`train.py`



