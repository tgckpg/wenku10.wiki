# 爬虫

* 爬虫是一种宏语言，它可以用来告诉 wenku10 如何抓取网页并将其打包为书本。
* 你可以从 [wenku10-samples](https://github.com/tgckpg/wenku10-samples) 项目找到范例。欢迎提交更多。
* 现在有四种抓取行为：
   1. URL 定义；
   2. 查找&过滤；
   3. 标记；
   4. 提取信息。

## 脚本指南
来聊聊爬虫编辑器的基本操作吧。

### 进阶脚本
如果需要更多信息，请移步[高级爬虫](en-spider-advanced)页面。

### 爬虫编辑器
![Spider Editor](https://tgckpg.github.io/wenku10/zh-cn/spidercontext.png)  
通过顶部菜单进入爬虫编辑器。  

![Spider Editor](https://tgckpg.github.io/wenku10/zh-cn/spidereditor.png)  
爬虫编辑器包括三个部分：
   1. 菜单；
   2. 步骤预览；
   3. 活动日志。

#### 菜单
![Top menu](https://tgckpg.github.io/wenku10/zh-cn/spider-top-menu.png)  
功能按键从左到右依次为：

   1. 选择步骤；
   2. 创建选定步骤；
   3. 测试运行；
   4. 打开脚本；
   5. 保存当前脚本；
   6. 当前脚本另存为...
：

#### 步骤预览
![Basic steps](https://tgckpg.github.io/wenku10/zh-cn/basic%20steps.png)

步骤预览为爬取过程提供了可视化界面。每个步骤都拥有其自己的行为，有四种操作最为常用。

#### URL 定义 - 网址列表
![URL List](https://tgckpg.github.io/wenku10/zh-cn/urllist%20dialog.png)  

网址列表是一串基于给定的参数执行下载动作的 URL 定义集合。它将已下载的内容传给下一步操作。

概览：
   1. 传入：如果上一步输入的是 URL，则接受它们；
   2. 前缀：所有 URL（传入的/已定义的）前面要添加的文本；
   3. URL：网页地址。
   
#### 查找并替换 - 过滤 //app 里面这面写的，先这么翻译了（为啥前面是 filter 这是 finder 啊）
这一步无法独立使用，必须接受前面传入的参数。

![Find and replace](https://tgckpg.github.io/wenku10/zh-cn/find.png)

在这个特殊的步骤中有两种可用模式：
   1. 匹配：获取匹配的内容；
   2. 替换：替换内容。

下面的图片可以用来解释这两种模式：
![Find modes](https://tgckpg.github.io/wenku10/ja/modeexp.png)  

#### 映射 - 标记
这一步基于内容表格，并且不能独立使用。

![Mappings](https://tgckpg.github.io/wenku10/zh-cn/marker.png)  

虽然这步有点复杂，但跟着下面的解释很容易看明白。

![Marking process](https://tgckpg.github.io/wenku10/ja/markingprocess.png)  
在创建项目时会先初始化一个容器，然后映射过程将利用已定义的模式来把对应的卷目/章节标题和参数放到创建的容器中。我们姑且称其为 TOC 容器。

![Marking process 2](https://tgckpg.github.io/wenku10/ja/markingzoomout.png)  
This container is globally accessible by all steps following.、And each marker behind will try to trace back to this container and proceed with action. After the whole procedure is completed, a TOC is then constructed for use.

##### Async and sub-processes
![Async and sub-processes](https://tgckpg.github.io/wenku10/ja/SyncAndAsyncSubprocess.png)

Image of the Sync sub-process / Async sub-process. (Async sub-process is currently available on the marker step only. Sub-processes in other steps are synchronous)

###### Sub-process
Once you clicked the sub-process button. You will then be directed to the sub-process page.

![Sub-process page](https://tgckpg.github.io/wenku10/en-us/subprocess.png)  

Note that the "Start" breadcrumb will also changed to "Start > step name".

Sub-process is a procedure use the parent process as a starting point. Using the given parameters for further processing.
For example, the chapter mappings uses the parameter passed from the parent process.( Generally the URL location of the chapter contents ). Then perform its own download / find / filter actions. (Please see the sample provided in [wenku10-samples](https://github.com/tgckpg/wenku10-samples) project. )

###### Asynchronous sub-process
It is not practical to download the entire collection of the title as it might take a very long time for it to download all the contents and parsing it if the title is a big series. So here comes the idea for asynchronous sub-process.

![Spider processing](https://tgckpg.github.io/wenku10/ja/spiderprocessing.png)

The *synchronous* sub-process will performs on the parsing stage before you can actually open it.

In the other way around when the script contains a *synchronous* sub-process in chapter mappings.、It will actually download all chapters until then end. Please do not do this, this is both harmful to the web and takes your time. ( Me and the victims web master will frown upon you )

So make the process *asynchronous* whenever it is possible! It saves your time and the bandwidth. The sub-process will begin on each chapter you clicked. That is, when you click the chapter, it runs the sub-process in the marker step( i.e. downloads this specific chapter and parse it for you ).

![The action of the sub-process](https://tgckpg.github.io/wenku10/ja/tocsubprocess.png)  

However, the step chain can only carry 1 sub-process. When an async sub-process is defined in an async sub-process. Only the first sub-process chain will be taken action as the application does not know when to start the inner process. Please use it wisely.  

This is the end of the tutorial. Remember there is a handy test button on each of step. Please give suggestions if you can enhance the flow of script making. Thank you:)
