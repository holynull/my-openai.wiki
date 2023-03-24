
OpenAI的收费账号和ChatGPT Plus不是一回事。

有了OpenAI的付费账号，每次调用OpenAI的API接口需要付费

[价格表连接](https://openai.com/api/pricing)

包括训练模型都是要调用API的，都需要收费。模式应该是用户后付费，用户需要绑定信用卡。

不付费的话，会有Rate Limit之类的限制。

Playground使用就会扣费。Playground，是一个方便的UI。户先通过预设置，然后来体验已经训练好的模型。

自定义训练的模型可能也可以放到Playground上，让用户体验。

fine-tuning翻译过来是微调的意思。

是在openai提供的基础模型上，训练用户自定义的模型。基础模型包括：davinci / curie / babbage / ada

文档建议用ada，原因是性价比高，物美价廉。

但是，个人认为如果想要达到更好的效果，还是需要具体了解一下每个模型适用范围，或者适用解决方案。

可能各种模型的算法或者原理各不相同
