OpenAI训练项目：https://github.com/holynull/my-openai

在执行`make create`前，需要执行`souce ./set_api_key.sh`，来设置API Key。

创建训练任务之后，过了几分钟后，job进入队列。直到训练结束需要30分钟左右。

```
$ make create
openai api fine_tunes.create -t dataset_1.jsonl -m davinci --suffix "metapath_"
Found potentially duplicated files with name 'dataset_1.jsonl', purpose 'fine-tune' and size 1182 bytes
file-iHObftBDRzIcrSqJqWUq5mOv
Enter file ID to reuse an already uploaded file, or an empty string to upload this file anyway: 
Upload progress: 100%|█████████████████████████████████████████████████████████████| 1.18k/1.18k [00:00<00:00, 637kit/s]
Uploaded file from dataset_1.jsonl: file-rhvEth5S8yPPCw3O0JdeGL2z
Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
Streaming events until fine-tuning is complete...

(Ctrl-C will interrupt the stream, but not cancel the fine-tune)
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [17:59:07] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:00:23] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:04:18] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:05:18] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:07:58] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued
[2023-03-27 18:08:44] Fine-tune is in the queue. Queue number: 31
[2023-03-27 18:10:19] Fine-tune is in the queue. Queue number: 30
[2023-03-27 18:10:27] Fine-tune is in the queue. Queue number: 29
[2023-03-27 18:10:34] Fine-tune is in the queue. Queue number: 28

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:11:19] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued
[2023-03-27 18:08:44] Fine-tune is in the queue. Queue number: 31
[2023-03-27 18:10:19] Fine-tune is in the queue. Queue number: 30
[2023-03-27 18:10:27] Fine-tune is in the queue. Queue number: 29
[2023-03-27 18:10:34] Fine-tune is in the queue. Queue number: 28
[2023-03-27 18:13:22] Fine-tune is in the queue. Queue number: 27

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:15:33] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued
[2023-03-27 18:08:44] Fine-tune is in the queue. Queue number: 31
[2023-03-27 18:10:19] Fine-tune is in the queue. Queue number: 30
[2023-03-27 18:10:27] Fine-tune is in the queue. Queue number: 29
[2023-03-27 18:10:34] Fine-tune is in the queue. Queue number: 28
[2023-03-27 18:13:22] Fine-tune is in the queue. Queue number: 27
[2023-03-27 18:15:37] Fine-tune is in the queue. Queue number: 26
[2023-03-27 18:17:22] Fine-tune is in the queue. Queue number: 25
[2023-03-27 18:17:26] Fine-tune is in the queue. Queue number: 24
[2023-03-27 18:17:45] Fine-tune is in the queue. Queue number: 23

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:18:47] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued
[2023-03-27 18:08:44] Fine-tune is in the queue. Queue number: 31
[2023-03-27 18:10:19] Fine-tune is in the queue. Queue number: 30
[2023-03-27 18:10:27] Fine-tune is in the queue. Queue number: 29
[2023-03-27 18:10:34] Fine-tune is in the queue. Queue number: 28
[2023-03-27 18:13:22] Fine-tune is in the queue. Queue number: 27
[2023-03-27 18:15:37] Fine-tune is in the queue. Queue number: 26
[2023-03-27 18:17:22] Fine-tune is in the queue. Queue number: 25
[2023-03-27 18:17:26] Fine-tune is in the queue. Queue number: 24
[2023-03-27 18:17:45] Fine-tune is in the queue. Queue number: 23
[2023-03-27 18:20:54] Fine-tune is in the queue. Queue number: 22
[2023-03-27 18:21:33] Fine-tune is in the queue. Queue number: 21
[2023-03-27 18:21:34] Fine-tune is in the queue. Queue number: 20
[2023-03-27 18:24:03] Fine-tune is in the queue. Queue number: 19
[2023-03-27 18:24:10] Fine-tune is in the queue. Queue number: 18

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:28:02] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued
[2023-03-27 18:08:44] Fine-tune is in the queue. Queue number: 31
[2023-03-27 18:10:19] Fine-tune is in the queue. Queue number: 30
[2023-03-27 18:10:27] Fine-tune is in the queue. Queue number: 29
[2023-03-27 18:10:34] Fine-tune is in the queue. Queue number: 28
[2023-03-27 18:13:22] Fine-tune is in the queue. Queue number: 27
[2023-03-27 18:15:37] Fine-tune is in the queue. Queue number: 26
[2023-03-27 18:17:22] Fine-tune is in the queue. Queue number: 25
[2023-03-27 18:17:26] Fine-tune is in the queue. Queue number: 24
[2023-03-27 18:17:45] Fine-tune is in the queue. Queue number: 23
[2023-03-27 18:20:54] Fine-tune is in the queue. Queue number: 22
[2023-03-27 18:21:33] Fine-tune is in the queue. Queue number: 21
[2023-03-27 18:21:34] Fine-tune is in the queue. Queue number: 20
[2023-03-27 18:24:03] Fine-tune is in the queue. Queue number: 19
[2023-03-27 18:24:10] Fine-tune is in the queue. Queue number: 18
[2023-03-27 18:29:04] Fine-tune is in the queue. Queue number: 17
[2023-03-27 18:31:11] Fine-tune is in the queue. Queue number: 16
[2023-03-27 18:32:13] Fine-tune is in the queue. Queue number: 15
[2023-03-27 18:32:15] Fine-tune is in the queue. Queue number: 14
[2023-03-27 18:35:21] Fine-tune is in the queue. Queue number: 13
[2023-03-27 18:35:43] Fine-tune is in the queue. Queue number: 12

Stream interrupted (client disconnected).
To resume the stream, run:

  openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP


# zhangleping @ zhanglepingdeMacBook-Pro-13 in ~/github.com/holynull/my-openai on git:main x [18:36:19] 
$ openai api fine_tunes.follow -i ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 17:58:16] Created fine-tune: ft-Lz0QiUK74YOtADn08QYH3VGP
[2023-03-27 18:02:44] Fine-tune costs $0.03
[2023-03-27 18:02:45] Fine-tune enqueued
[2023-03-27 18:08:44] Fine-tune is in the queue. Queue number: 31
[2023-03-27 18:10:19] Fine-tune is in the queue. Queue number: 30
[2023-03-27 18:10:27] Fine-tune is in the queue. Queue number: 29
[2023-03-27 18:10:34] Fine-tune is in the queue. Queue number: 28
[2023-03-27 18:13:22] Fine-tune is in the queue. Queue number: 27
[2023-03-27 18:15:37] Fine-tune is in the queue. Queue number: 26
[2023-03-27 18:17:22] Fine-tune is in the queue. Queue number: 25
[2023-03-27 18:17:26] Fine-tune is in the queue. Queue number: 24
[2023-03-27 18:17:45] Fine-tune is in the queue. Queue number: 23
[2023-03-27 18:20:54] Fine-tune is in the queue. Queue number: 22
[2023-03-27 18:21:33] Fine-tune is in the queue. Queue number: 21
[2023-03-27 18:21:34] Fine-tune is in the queue. Queue number: 20
[2023-03-27 18:24:03] Fine-tune is in the queue. Queue number: 19
[2023-03-27 18:24:10] Fine-tune is in the queue. Queue number: 18
[2023-03-27 18:29:04] Fine-tune is in the queue. Queue number: 17
[2023-03-27 18:31:11] Fine-tune is in the queue. Queue number: 16
[2023-03-27 18:32:13] Fine-tune is in the queue. Queue number: 15
[2023-03-27 18:32:15] Fine-tune is in the queue. Queue number: 14
[2023-03-27 18:35:21] Fine-tune is in the queue. Queue number: 13
[2023-03-27 18:35:43] Fine-tune is in the queue. Queue number: 12
[2023-03-27 18:37:02] Fine-tune is in the queue. Queue number: 11
[2023-03-27 18:37:37] Fine-tune is in the queue. Queue number: 10
[2023-03-27 18:38:21] Fine-tune is in the queue. Queue number: 9
[2023-03-27 18:40:01] Fine-tune is in the queue. Queue number: 8
[2023-03-27 18:40:05] Fine-tune is in the queue. Queue number: 7
[2023-03-27 18:42:24] Fine-tune is in the queue. Queue number: 6
[2023-03-27 18:42:38] Fine-tune is in the queue. Queue number: 5
[2023-03-27 18:42:42] Fine-tune is in the queue. Queue number: 4
[2023-03-27 18:44:12] Fine-tune is in the queue. Queue number: 2
[2023-03-27 18:44:13] Fine-tune is in the queue. Queue number: 2
[2023-03-27 18:45:02] Fine-tune is in the queue. Queue number: 1
[2023-03-27 18:45:32] Fine-tune started
[2023-03-27 18:47:43] Completed epoch 1/4
[2023-03-27 18:47:44] Completed epoch 2/4
[2023-03-27 18:47:45] Completed epoch 3/4
[2023-03-27 18:47:45] Completed epoch 4/4
[2023-03-27 18:48:26] Uploaded model: davinci:ft-personal:metapath-2023-03-27-10-48-25
[2023-03-27 18:48:27] Uploaded result file: file-c7xvLVlHgb9DtuqUVnesTdPK
[2023-03-27 18:48:27] Fine-tune succeeded

Job complete! Status: succeeded 🎉
Try out your fine-tuned model:

openai api completions.create -m davinci:ft-personal:metapath-2023-03-27-10-48-25 -p <YOUR_PROMPT>
```