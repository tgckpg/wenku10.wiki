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

### 进阶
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
此容器是可供全局使用的，后面的每一个标记都会尝试访问它并按要求处理信息。一旦全部处理完成，TOC 就会按预定使用目的编排内容。

##### 异步操作与子进程
![Async and sub-processes](https://tgckpg.github.io/wenku10/ja/SyncAndAsyncSubprocess.png)

同步子进程与异步子进程的图片。（异步子进程目前仅在标记步骤中可用，其他步骤中的子进程都是同步操作的。）

###### 子进程
一旦单击“子进程”按钮，你会被直接引导进子进程页面。

![Sub-process page](https://tgckpg.github.io/wenku10/zh-cn/subprocess.png)  

注意，导航栏的“Start”将会变为“Start > 当前步骤名称”。

子进程是利用父进程作为入口点的程序，为之后的处理使用给定的参数运行。
举个例子，章节映射使用父进程传递来的参数（通常是本节内容的 URL 位置），接着执行它自己的下载/查找/过滤行为（可以在给出的范例 [wenku10-samples](https://github.com/tgckpg/wenku10-samples) 中查看）。

###### 异步子进程
因为完整下载所有内容并处理它们会花费大量时间，所以才有了编写异步子进程以避免不必要的操作这个想法。

![Spider processing](https://tgckpg.github.io/wenku10/ja/spiderprocessing.png)

*同步*子进程将会在你打开分析步骤前执行。

从另一方面讲，如果章节映射脚本中包含一个*同步*子进程，它将会从头到尾下载所有内容。请不要这么做，这样会对网站服务器端造成极大问题（我和站长们挺头疼的）并浪费你的时间。

所以无论如何都必须实现让进程能够*异步*操作，这能够节约时间和带宽，仅当你单击某个章节时子进程才会开始工作。也就是说，当你单击一个章节，程序才会在映射步骤中执行对应的子进程（例如下载特定章节并处理它）。

![The action of the sub-process](https://tgckpg.github.io/wenku10/ja/tocsubprocess.png)  

然而，一个步骤链只能包含一个子进程。当定义了多个异步子进程时，因为应用不知道何时启动这些子进程，所以只有第一个会被执行。请小心使用。

以上就是教程的全部内容。提示一下，最好在设置完每一步后执行测试检查脚本能否运行。如果你对操作流程有更好的建议请及时提出，谢谢:)
