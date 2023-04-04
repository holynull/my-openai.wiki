## LLaMA Adapter

LLaMA Adapter应该是在LLaMA 7B模型上训练出来的一个模型。

用户可以在LLaMA Adapter基础上，通过fine tuning训练自己的自然语言模型。

而LLaMA是Meta AI（就是脸书）的AI架构，跟OpenAI的GPT3和4不同，这个是开源的。

LLaMA Adapter可能是上海的一个团队做的。 因为是站在LLaMA基础上，性能各方面比较有优势。

尤其比OpenAI在应用开发团队对数据安全方面的要求，更有优势。

这种就是我们自己可以搭建服务器，购买gpu，在自己的系统内部训练模型。然后，可以控制模型的使用权限。

安装步骤，基本很顺利。

注意：需要安装LLaMA 7B模型，官方是需要填一个google form申请。安装文档也提供了非官方的下载渠道。但是文件很大，将近13G。

## 对prompt-completion的理解

prompt-completion就像coding的时候代码提示功能。

自然语言模型的智能的地方，是根据用户提供的prompt，然后将用户没有提供的部分completion输出给用户。说白了就是智能帮用户把语言补全。

就像在之前，利用text-davinci-003模型对提供的文字，生成提问。

原理是，向模型（text-davinci-003）提供prompt：

```
请根据文字生成相关的问题：

文字：
xxxxxxxxxxxxxxxxxxxxxxxxxxxx（采集的MetaPath的文字）

问题：
1.

```
模型经过智能分析后，将`1.`后面补全，而补全的内容就是completion。

最后我们得到下面的结果。
```
请根据文字生成相关的问题：

文字：
xxxxxxxxxxxxxxxxxxxxxxxxxxxx（采集的MetaPath的文字）

问题：
1. aaaaaaaaaaaaaaaaaaaaa?
2. aaaaaaaaaaaaaaaaaaaaa?
3. aaaaaaaaaaaaaaaaaaaaa?
4. aaaaaaaaaaaaaaaaaaaaa?
5. aaaaaaaaaaaaaaaaaaaaa?

```

而微调或者训练，是我们需要告诉模型，如果用户输入这样的prompt，应该补全什么样的completion。

而例如chatbot的训练，训练的原理也是在prompt-completion基础上演化来的。基础都是prompt-completion这种形式。

