我们使用labelImg工具来实现图片数据集的标注。
labelImg是开源的Python工具包，其代码和详细介绍可查阅GitHub
[labelImg](https://github.com/tzutalin/labelImg)
我们通过`pip install labelImg`命令来安装labelImg，该命令跟平台无关，不管在Windows、Linux和MacOS上均可执行。

首先介绍下pip工具。
pip 是 Python 包管理工具，该工具提供了对Python 包的查找、下载、安装、卸载的功能。
Python 2.7.9 + 或 Python 3.4+ 以上版本都自带 pip 工具。
pip默认是从国外网站上下载要安装的工具包，通常会因为网络错误等原因导致下载失败。
为了避免下载失败，我们需要将pip的镜像源切换为国内的镜像源。

常用国内镜像源：
阿里云：https://mirrors.aliyun.com/pypi/simple
清华：https://pypi.tuna.tsinghua.edu.cn/simple
中国科技大学 https://pypi.mirrors.ustc.edu.cn/simple/
豆瓣：http://pypi.douban.com/simple/

镜像源的切换有如下的一些方式：
临时切换：pip install -i 镜像源 包名，例如： `pip install -i https://mirrors.aliyun.com/pypi/simple labelImg`
永久切换：
方式1：pip config set global.index-url + 源地址。例如：`pip config set global.index-url https://mirrors.aliyun.com/pypi/simple`

方式2：
在linux下，修改 ~/.pip/pip.conf (没有就创建一个文件夹及文件。文件夹要加“.”，表示是隐藏文件夹)
`[global]`
`timeout = 300`
`index-url = https://mirrors.aliyun.com/pypi/simple`
`[install]`
`trusted-host=aliyun.com`
在window下，在%USERPROFILE%目录下创建pip目录，再新建文件pip.ini。内容同上。USERPROFILE文件夹路径可通过`set USERPROFILE`命令查询。
镜像源设置后可通过`pip config list`查看。


labelImg安装成功后在控制台输入`labelImg`可启动labelImg工具。


