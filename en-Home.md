## Introduction
wenku10 is a simple but versatile text reader. It can analyze a formatted txt document into a book, together with the bookmark and sync capabilities.  

Features that are worth to mention：

1. [Spider](en-spider) - Custom script that crawls a web page and craft them into a book.
2. [EBWin](en-ebwin) -  a dictionary format that you could search words when reading
3. [OneDrive](en-onedrive) - Sync book titles, bookmarks and more.

## Manual
### Usage
* Basic Navigation
  * [Start](en-app-basic-start)
  * Book Access
    * [Local Documents](en-app-basic-local-documents)
    * [Zone Spiders](en-app-basic-zone-spiders)
    * [Book Spiders](en-app-basic-book-spiders)
    * [Online Script Directory](en-app-basic-online-script-directory)
  * [Book Info View](en-app-basic-book-info-view)
    * [MS Cognitive Service](en-app-basic-info-cognitive-serv)
  * [Book Info view](en-app-basic-book-info-view)
  * [Content Reader](en-app-basic-content-reader)
  * ???
* Importing files
  * [Text file format](en-doc-text-file-format)
  * [Spider script](en-app-basic-home#importing-spider-script)
* [Settings](en-appset)
  * [Storage](en-appset)
  * Appearance
    * [Content Reader](en-appset-appr-content-reader)
    * [Theme](en-appset-appr-theme)
    * [Layout](en-appset-appr-layout)
  * [Language](en-appset-language)
  * [Advanced](en-appset)

## For Tech Priest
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