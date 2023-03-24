# OpenAI 文档阅读笔记一 fine-tuning

OpenAI的收费账号和chatgpt plus不是一回事。
openai的付费账号，是每次调用openai的api接口需要付费，他们有一个price页面明码标价。
包括训练模型都是要调用api的，都需要收费。模式应该是用户后付费，用户需要绑定信用卡。
不付费的话，会有rate limit之类的。
playground使用就会扣费。playground我理解，就是一个方便的ui，让用户先通过预设置，然后来体验已经训练好的模型。
自定义训练的模型可能也可以放到palyground上，让用户体验。

fine-tuning翻译过来是微调的意思。
就是在openai提供的基础模型上，训练自己的模型。基础模型包括：davinci curie babbage ada
文档建议用ada，原因是性价比高，物美价廉。
但是，个人认为如果想要达到更好的效果，还是需要具体了解一下每个模型适用范围，或者适用解决方案。
可能各种模型的算法或者原理各不相同
