这里以Ubuntu平台为背景介绍如何用Darknet训练自定义数据集。\
自定义数据集用我们前面标注过的anchor_milk_250和yuanqisenlin_peach_480。\
Windows平台的训练方式和Ubuntu平台是一样的。

# 准备工作
训练前需要准备以下文件：
1. Darknet代码编译后得到的可执行文件
1. 自定义数据集切分为训练集和验证集。文件路径分别保存到train.txt和valid.txt中。
1. 修改yolov4-tiny-custom.cfg文件中必须的参数。
1. 预训练模型yolov4-tiny.conv.29
1. *.data文件。输入classes个数、train.txt/valid.txt路径、classes.txt路径。
1. classes.txt文件。内容是label名称列表，我们这里是anchor_milk_250和yuanqisenlin_peach_480。

# 数据集切分
数据准备要注意将标注生成的YOLO格式txt文件和图片文件放到同一个目录下。\
数据的切分有以下几个建议：
1. 每个label的数量应该大致均衡。比如这里的anchor_milk_250和yuanqisenlin_peach_480，我们都是各70个label。
1. 训练集和验证集的比例建议是9:1或者8:2。
1. 训练集和验证集都应该包罗可能出现的各种图像。比如可能出现的形状、角度、灯光效果等。
1. 要想效果好，数据量应该足够大。简单来讲应该是越多越好。
切分好数据集后，将用作训练的图片路径保存到train.txt中，验证用的图片路径保存到valid.txt中。\
一行表示一张图片的路径。

# yolov4-tiny-custom.cfg文件参数修改
cfg文件中参数很多，我们目前只做一些基本的修改。\
cfg文件中参数的配置，对训练出的模型效果有直接的影响。
我们这里需要先关注以下的参数：
* net节点的batch和subdivisions。
>这两个参数的值跟训练机器的内存大小有关系。batch默认设置为64，意思是每64个样本更新一次参数。 \
>设置subdivisions=16，意思是将batch分割为subdivisions个子batch，每个子batch的大小为batch/subdivisions。 \
>如果训练的过程中提示out of memory，可以将subdivision的值再设置大点，比如为32或者64。
* net节点的width和height。是指训练的神经网络的宽度和高度，值需要设置为32的倍数。
> 一般来讲，这两个值设置的越大，效果相对会越好，当然我们值也不能设置超过图像的宽度和高度。 \
> 这里先用默认的值设置为416和416。
* net节点的max_batches值。是指我们训练的最大批次数，值越大耗时会越久。max_batches的设置有3个基本准则。
> 1. max_batches = classes * 2000 
> 1. max_batches的值不能小于图片的数量。 
> 1. max_batches的值不能小于6000。 
* net节点的steps值。steps = 80% * max_batches, 90% * max_batches
* yolo节点的classes值。修改为class的个数，每个yolo节点的calsses值都要修改。
* convolutional节点的filteres值。
> 这里的convolutional节点是指离yolo最近的，filters=(classes + 5)* (number of mask)。 \
> (number of mask)是指靠近的yolo节点的mask的个数。 \
> 每个离yolo节点最近的convolutional节点都要做修改。 

# 训练实施
进入到编译成可执行文件的Darknet目录后在Terminal中输入以下命令可开始训练。
> ./darknet detector train *.data文件的路径 *.cfg文件的路径 预训练模型的路径

训练开始后能看到预估剩余训练时间。\
如果在训练的过程中看到avg loss为nan那么说明训练可能出错了。如果是出现在其他行那么没关系。

# 参考资料
https://github.com/AlexeyAB/darknet
