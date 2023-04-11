主要参考：

https://github.com/ymcui/Chinese-LLaMA-Alpaca

在开发环境MBP上安装Chinese Alpaca 13B。

首先，创建一个工作目录`chinese-llama-alpaca`，然后在工作目录中执行：

```
git clone https://github.com/huggingface/transformers.git
git clone https://github.com/ymcui/Chinese-LLaMA-Alpaca.git
```
因为所有的模型都是基于LLaMA 13B模型，所以需要先下载LLaMA 13B模型。

下载LLaMA 13B模型，到`LLaMA`目录下。按照`LLaMA/13B` `LLaMA/7B`这这样分目录管理模型。

这里可以选择直接下载hf版本的LLaMA 13B模型，这样就可以省略make中的`llama_hf`步骤。保存到`LLaMA/13B-hf`

下载地址：https://huggingface.co/decapoda-research/llama-13b-hf

然后下载Chinese Alpaca模型，https://drive.google.com/file/d/1gzMc0xMCpXsXmU1uxFlgQ8VRnWNtDjD8/view?usp=share_link

保存到`chinese-alpaca/13B-lora`

将参考文档的步骤，整理到Makefile中，依次执行就可以。

说明：
1. clone_transfers 安装transfers源码
2. install_llama_cpp 安装llama.cpp，用来在mac上用cpu跑模型
3. install 预安装软件
4. llama_hf 将llama模型转成hf格式
5. LoRA_Weight 安装LoRA补丁，解决llama Weight的问题
6. llama_cpp 生成llama cpp的文件
5. run 启动可交互的终端

```
MODEL_SIZE=13B
LLAMA_PATH=./LLaMA
CHINESE_ALPACA_PATH=./chinese-alpaca
LORA_OUT_PATH=./zh-models

clone_transfers:
	git clone https://github.com/huggingface/transformers.git
install_llama_cpp:
	git clone https://github.com/ggerganov/llama.cpp
	cd llama.cpp
	make
install:
	pip install git+https://github.com/huggingface/transformers
	pip install sentencepiece
	pip install peft
llama_hf:
	python transformers/src/transformers/models/llama/convert_llama_weights_to_hf.py \
    	--input_dir $(LLAMA_PATH)/$(MODEL_SIZE) \
    	--model_size $(MODEL_SIZE) \
    	--output_dir $(LLAMA_PATH)/$(MODEL_SIZE)-hf 

LoRA_Weight:
	python Chinese-LLaMA-Alpaca/scripts/merge_llama_with_chinese_lora.py \
    	--base_model $(LLAMA_PATH)/$(MODEL_SIZE)-hf \
    	--lora_model $(CHINESE_ALPACA_PATH)/$(MODEL_SIZE)-lora \
    	--model_size $(MODEL_SIZE) \
    	--output_dir $(LORA_OUT_PATH)
	mkdir $(LORA_OUT_PATH)/$(MODEL_SIZE)
	mv $(LORA_OUT_PATH)/consolidated.0*.pth $(LORA_OUT_PATH)/$(MODEL_SIZE)/
	mv $(LORA_OUT_PATH)/params.json $(LORA_OUT_PATH)/$(MODEL_SIZE)/
llama_cpp:
	python llama.cpp/convert-pth-to-ggml.py zh-models/$(MODEL_SIZE)/ 1
	llama.cpp/quantize ./zh-models/$(MODEL_SIZE)/ggml-model-f16.bin ./zh-models/$(MODEL_SIZE)/ggml-model-q4_0.bin 2
run:
	llama.cpp/main -m zh-models/$(MODEL_SIZE)/ggml-model-q4_0.bin --color -f llama.cpp/prompts/alpaca.txt -ins -c 2048 --temp 0.2 -n 256 --repeat_penalty 1.3
```