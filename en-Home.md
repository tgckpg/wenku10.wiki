## Introduction
wenku10 is a simple but versatile text reader. It can analyze a formatted txt document into a book, together with the bookmark and sync capabilities.  

Features that are worth to mention：

1. [Spider](en-spider) - Custom script that crawls a web page and craft them into a book.
2. [EBWin](en-ebwin) -  a dictionary format that you could search words when reading
3. [OneDrive](en-onedrive) - Sync book titles, bookmarks and more.

## Manual
### Usage
* Basic Navigation
  * [Start page](en-app-basic-start)
  * [Home page](en-app-basic-home)
  * [Book Info Page](en-app-basic-book-info-view)
  * [Content Reader](en-app-basic-content-reader)
  * [Secret page](en-app-basic-secret)
    * [Home page](en-app-basic-secret-home)
    * [Member](en-app-secret-member)
    * [Navigation pages](en-app-secret-nav)
    * [Search](en-app-secret-search)
    * [Bookshelf](en-app-secret-bookshelf)
* Importing files
  * [Text file format](en-doc-text-file-format)
  * [Spider script](en-spider-import)
* [Settings](en-appset)
  * [Data](en-appset-data)
  * Themes
    * [Content Reader](en-appset-theme-content-reader)
    * [Theme](en-appset-theme-theme)
    * [Layout](en-appset-theme-layout)
  * [Language](en-appset-lang)
  * [Advanced](en-appset-advanced)

## For Tech Priest
1. [Checking out & compiling](en-doc-checkout-compile)
2. [Implementing features](en-doc-impl)
  * [The libraries](en-doc-libs)
    * [libeburc](en-doc-libs-libeburc) - EBWin dictionary implementation
    * [libwenku8](en-doc-libs-libwenku8) - Core library of wenku10
      * [The _X_ Class](en-doc-libs-libwenku8-wenku8-Ext)
    * [libpenguin](en-doc-libs-libpenguin) - Base library of every project I made
      * [Logging](en-doc-Net-Astropenguin-Logging)
    * [libtaotu](en-doc-libs-libtaotu) - The spider
    * [libtranslate](en-doc-libs-libtranslate) - Text translation using native codes
  * [Basic Structure](en-doc-basic-structure)
  * [Syntax & Coding style](en-doc-code-style)