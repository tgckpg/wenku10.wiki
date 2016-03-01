## 簡介
wenku10 是一個簡潔實用的文字閱讀器。能分析純文字檔的格式並轉為電子書，同時也支援編製目錄、同步書籤等功能。

不容錯過的功能：

1. [Spider](en-spider) - 自定 Script 來抓取網頁的內容並將其編製成電子書
2. [EBWin](en-ebwin) -  字典格式，可於閱讀時隨點隨查
3. [OneDrive](en-onedrive) - 同步書籍標題、書籤……等

## 手冊
### 開始使用
* 基礎導覽
  * [開始](zh_tw-app-basic-start)
  * [首頁](zh_tw-app-basic-home)
  * [書籍資訊頁](zh_tw-app-basic-book-info-view)
  * [閱讀器](zh_tw-app-basic-content-reader)
  * ???
* 匯入檔案
  * [純文字檔](en-doc-text-file-format)
  * [Spider Script](zh_tw-app-basic-home#importing-spider-script)
* [設定](zh_tw-appset)
  * [儲存空間](zh_tw-appset)
  * 外觀
    * [內容閱讀器](en-appset-appr-content-reader)
    * [主題](en-appset-appr-theme)
    * [佈局](en-appset-appr-layout)
  * [語言](zh_tw-appset-language)
  * [進階](zh_tw-appset)

## 技術文件（英文）
1. [Checking out & compiling](en-doc-checkout-compile)
2. [Implementing features](en-doc-impl)
  * [Class Structure](en-doc-basic-structure)
  * [The libraries](en-doc-libs)
    * [libeburc](en-doc-libs-libeburc) - EBWin dictionary implementation
    * [libwenku8](en-doc-libs-libwenku8) - Core library of wenku10
      * [The _X_ Class](en-doc-libs-libwenku8-wenku8-Ext)
    * [libpenguin](en-doc-libs-libpenguin) - Base library of every project I made
      * [Logging](en-doc-Net-Astropenguin-Logging)
    * [libtaotu](en-doc-libs-libtaotu) - The spider
    * [libtranslate](en-doc-libs-libtranslate) - Text translation using native codes
  * [Syntax & Coding style](en-doc-code-style)
