## 介绍
wenku10 是一个简单，多用途的文本阅读器。它可以将格式化的文本转化为书本的形式，并且拥有书签和同步的功能。

值得一提的功能包括：

1. [爬虫](zh_cn-spider) - 利用自定义脚本抓取网站上的书籍；
2. [EBWin](zh_cn-ebwin) - 在阅读中即可查阅生词；
3. [OneDrive 同步](zh_cn-onedrive) - 一次同步，随处阅读。

## 使用说明
### 基本
* 导航
  * [起始页](zh_cn-app-basic-start)
  * [主页](zh_cn-app-basic-home)
  * [书籍信息页](zh_cn-app-basic-book-info-view)
  * [正文页](zh_cn-app-basic-content-reader)
  * ???
* 导入文件
  * [文本格式](zh_cn-doc-text-file-format)
  * [爬虫脚本](zh_cn-app-basic-home#导入爬虫脚本)
* [设置](zh_cn-appset)
  * [资料](zh_cn-appset)
  * 外观
    * [正文](zh_cn-appset-appr-content-reader)
    * [主题](zh_cn-appset-appr-theme)
    * [排版](zh_cn-appset-appr-layout)
  * [语言](zh_cn-appset-language)
  * [高级](zh_cn-appset)

## 进阶（暂时不提供中文版本）
1. [签出&编译](en-doc-checkout-compile)
2. [实现中的功能](en-doc-impl)
  * [类框架](en-doc-basic-structure)
  * [库](en-doc-libs)
    * [libeburc](en-doc-libs-libeburc) - EBWin 辞典的实现；
    * [libwenku8](en-doc-libs-libwenku8) - wenku10 的核心库；
      * [_X_ Class](en-doc-libs-libwenku8-wenku8-Ext)
    * [libpenguin](en-doc-libs-libpenguin) - 我编写的每个项目的基础库；
      * [登录](en-doc-Net-Astropenguin-Logging)
    * [libtaotu](en-doc-libs-libtaotu) - 爬虫；
    * [libtranslate](en-doc-libs-libtranslate) - 利用原生代码进行文本翻译；
    * [函数&代码风格](en-doc-code-style)  