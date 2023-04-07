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

