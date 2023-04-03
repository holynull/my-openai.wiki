这次主要是利用GPT3的模型，帮助生成更多的问题与答案。

## 第一步，把之前整理的关于MetaPath的数据，整理成一个csv文件：

文件头：

`title` 标题，MetaPath

`heading` 采集数据时采集到的标题

`content` 采集标题对应的文字内容

`tokens` 通过整理计算token的数量。这个算法可能不太合适GPT3，例子里采用的是2版本的方法。

`context` 合成数据上下文

最后生成的文件：https://github.com/holynull/my-openai/blob/main/data/data.csv

代码参考：https://github.com/holynull/my-openai/blob/main/gen_data.py

## 第二步，利用`GPT3`中的`text-davinci-003`模型，生成`questions`

简单说，就是向`text-davinci-003`输入如下`prompt`:

```
"Write questions based on the text below\n\nText: {context}\n\nQuestions:\n1."
```

`questions`字段就是`text-davinci-003`模型生成的问题。每一条数据，能够分析出若干条问题不等。

最后生成的文件：https://github.com/holynull/my-openai/blob/main/data/data_q.csv

代码参考：https://github.com/holynull/my-openai/blob/main/get_quetions.py

## 第三步，利用`GPT3`中的`text-davinci-003`模型，根据`context`和问题`questions`生成对应的`answers`

简单说，就是向`text-davinci-003`输入如下`prompt`:

```
 "Write answer based on the text below\n\nText: {row.context}\n\nQuestions:\n{row.questions}\n\nAnswers:\n1."
```

`answers`就是`questions`字段对应的问题的答案。

最后生成的数据：https://github.com/holynull/my-openai/blob/main/data/data_qa_35.csv

代码参考：https://github.com/holynull/my-openai/blob/main/get_answers.py

## 最后，把`data_qa_35.csv`中的`questions`和`answers`提取出来，生成dataset文件：

https://github.com/holynull/my-openai/blob/main/data/dataset_35.csv

可以看到，**这里有`137`个prompt-completion**。

代码参看：https://github.com/holynull/my-openai/blob/main/to_dataset.py

## 然后，对模型进行训练。

这次因为用了organization(支持GPT4)的API Key，所以不能在之前的模型基础上训练。所以，这次从`davinci`基础上开始训练。

模型名称：`davinci:ft-gpt4:eddie-2023-04-03-05-19-46`

```
$ openai api fine_tunes.follow -i ft-8TVKGM7o4WTXHYPkb2Vx8Fcy
[2023-04-03 12:51:35] Created fine-tune: ft-8TVKGM7o4WTXHYPkb2Vx8Fcy
[2023-04-03 12:51:48] Fine-tune costs $0.67
[2023-04-03 12:51:48] Fine-tune enqueued. Queue number: 10
[2023-04-03 12:54:21] Fine-tune is in the queue. Queue number: 9
[2023-04-03 12:55:24] Fine-tune is in the queue. Queue number: 8
[2023-04-03 13:07:04] Fine-tune is in the queue. Queue number: 7
[2023-04-03 13:07:06] Fine-tune is in the queue. Queue number: 6
[2023-04-03 13:08:01] Fine-tune is in the queue. Queue number: 5
[2023-04-03 13:08:25] Fine-tune is in the queue. Queue number: 4
[2023-04-03 13:08:29] Fine-tune is in the queue. Queue number: 3
[2023-04-03 13:09:44] Fine-tune is in the queue. Queue number: 2
[2023-04-03 13:11:07] Fine-tune is in the queue. Queue number: 1
[2023-04-03 13:12:32] Fine-tune is in the queue. Queue number: 0
[2023-04-03 13:14:50] Fine-tune started
[2023-04-03 13:17:01] Completed epoch 1/4
[2023-04-03 13:17:41] Completed epoch 2/4
[2023-04-03 13:18:21] Completed epoch 3/4
[2023-04-03 13:19:01] Completed epoch 4/4
[2023-04-03 13:19:47] Uploaded model: davinci:ft-gpt4:eddie-2023-04-03-05-19-46
[2023-04-03 13:19:48] Uploaded result file: file-5JUUI7nvXOECTPbrFsQ5QktC
[2023-04-03 13:19:48] Fine-tune succeeded

Job complete! Status: succeeded 🎉
Try out your fine-tuned model:

openai api completions.create -m davinci:ft-gpt4:eddie-2023-04-03-05-19-46 -p <YOUR_PROMPT>
```

_另，GPT4接口也可以用来生成问题和答案，但是使用过程中总是中途掉线。_

## 训练结果

```
- What is MetaPath?
MetaPath is a platform that enables users to swap or transfer tokens across chains, purchase NFTs and GameFi items with any tokens, and explore the metaverse universe with a multi-chain view.

- What about MetaPath's fee?
MetaPath only takes a small fee from each transaction.


- What is MetaPath Protocal's aim?
MetaPath Protocal's aim is to facilitate the use of digital assets.

- How much fee I will cost when trade nft on MetaPath?
The fee you will cost
 when trade nft on MetaPath is 0.3%
```

在Playground中，设置请参考：

<img width="1440" alt="image" src="https://user-images.githubusercontent.com/15973173/229462137-36dd5b95-6550-4fb2-8e32-88ef1fcbfd15.png">


