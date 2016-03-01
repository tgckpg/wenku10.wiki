# 主页

![Home page](https://tgckpg.github.io/wenku10/zh-cn/home-page.png)
上图是主页，因为我们什么都没添加，所以里面空荡荡的。说实话，这货就是一个增强型的文本阅读器，附送某些高级功能。

## 主工具栏

![Toolbar buttons](https://tgckpg.github.io/wenku10/zh-cn/spidercontext.png)

工具栏上有几个按钮，其下方是搜索栏。按钮从左到右依次是：

1. OneDrive 同步 - 同步书架和自动锚点；
2. [爬虫](#导入爬虫脚本) - 菜单中有两个选项，会在后面有关爬虫的部分中专门介绍；
3. 全部处理 - 处理所有已列出的文件；
4. [打开文件夹](#导入文件) - 选中的文件夹中所包含的文件会被扫描并罗列在应用中；
5. [书架](#书架切换) - 保存所有你感兴趣的书，无论是否可以离线阅读；
6. [设置](en-appset) - 跳转到设置选项。

## 使用阅读器

首先一定要让你们了解此页面是如何工作的，因为从最直观的角度看它和其他页面完全不同。要点是让各位明白如何添加内容，然后建立自己的阅读环境。

目前有两种途径添加书籍，第一种是使用  打开文件夹 按钮添加包含可用的文本文档的文件夹；第二种是通过[爬虫](zh_cn-spider)脚本添加内容，有关爬虫的内容会在[相关页面](zh_cn-spider)中详细描述。

## 导入文件
![Open file](https://tgckpg.github.io/wenku10/zh-cn/open-file.png)

在 [wenku10-samples](https://github.com/tgckpg/wenku10-samples) 项目中包含规范的示例文件。请先在“ja”文件夹中找到“10000.サンプル.txt”这个文件（提示：目前版本已完成纵向及横向排版的支持，因此不必担心排版问题。此处文件仅用于示意。）

单击 打开文件夹 按钮，找到上文所述文件所在位置并添加。

![Open file](https://tgckpg.github.io/wenku10/en-us/parse-progress.png)

选中文件夹后，其中包含的文件会显示在应用中（扫描速度快慢取决于文件数量）。通过单击不同的项目即可快速完成对文件的处理。

![Open file](https://tgckpg.github.io/wenku10/en-us/parse-success.png)

一旦处理完成，该本书会被做上标记。恭喜，你可以愉快的读书了！请进入[书籍信息页](zh_cn-book-info-view)开始阅读吧。

某些文件可能无法被识别，打开这种文件时你只能看到其原始的样式（除了阅读以外其他什么你都做不了，那些高级功能此时也只是浮云辣）。

![Open file](https://tgckpg.github.io/wenku10/en-us/parse-invalid.png)

![Source view](https://tgckpg.github.io/wenku10/en-us/source-view.png)

## 导入爬虫脚本

导入脚本很容易，只需要单击 爬虫 -> 导入爬虫，之后应用会自动生成一个带有蜘蛛图标的书本方块。单击它就可以启动爬虫程序爬取书本了。接下来的步骤都是一样的——转到[书籍信息页](zh_cn-book-info-view)进行阅读。

![Spider item](https://tgckpg.github.io/wenku10/en-us/spider-item.png)

你可以在 [wenku10-samples](https://github.com/tgckpg/wenku10-samples) 项目下找到同样的脚本。想了解如何编写脚本，请移步[爬虫](zh_cn-spider)介绍页面。

## 书架切换

书架只是记录下书籍的基本信息并保存在文件中，这个文件可以上传到 OneDrive 中。即使书籍不存在，其信息也会继续保留，直到你手动删除它。

为了“把某本书放入书架”，只需简单的右击一下这本书并选择添加到书架，这样就完成了！此时该书会多了一个心形记号，表示它已被收藏。

![Favourite](https://tgckpg.github.io/wenku10/en-us/favourite.png)