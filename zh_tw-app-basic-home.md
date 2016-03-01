# 首頁

![首頁](https://tgckpg.github.io/wenku10/en-us/home-page.png)
首頁，剛開始的時候這裡什麼都沒有。實際上你可以把這個 App 當作是「唯讀的記事本 + 一些功能」，而這些功能用起來可以增進閱讀純文字檔的體驗。

## 主工具列

![工具列按鈕](https://tgckpg.github.io/wenku10/en-us/spidercontext.png)

搜尋框上方的就是工具列了。從左至右分別為：

1. OneDrive 同步 - 同步書籤與自動錨點
2. [Spider 操作](#importing-spider-script) - 共有兩個功能。更詳細的說明請參閱 Spider 章節。
3. 處理全部 - 處理列表上的所有項目
4. [開啟純文字檔目錄](#importing-text-files) - 選擇了目錄後，其中的檔案將被掃描並追加在檔案列表底部。
5. [叫出書架](#toggling-bookshelf) - 叫出被標記為我的最愛的書籍。忽略原始檔的可用性
6. [設定](zh_tw-appset) - 前往設定頁

## 使用閱讀器

閱讀器提供了比其它頁面更多元的功能。在使用閱讀器之前最好瞭解一下閱讀器是怎麼運作的。這一段的重點著重於如何將文章提供給閱讀器，提供之後閱讀器會自動建構出閱讀環境。

目前將書籍內文提供給閱讀器的方法有兩種。第一種方法是點擊「開啟純文字檔目錄」按鈕來掃描所有能被解析的檔案。第二種方法是通過 [Spider](en-spider) Script 來取得文章，關於這部分可參考 [Spider 章節（英文）](en-spider)。

## 匯入純文字檔
![開啟檔案](https://tgckpg.github.io/wenku10/en-us/open-file.png)

[wenku10-samples](https://github.com/tgckpg/wenku10-samples) 中有一些範例。此處用的範例是 ja 資料夾中的「10000.サンプル.txt」。（注意：由於本 App 是針對直書的語系所做的，建議使用這種語言的檔案，此處僅用於說明結構。橫書的排版方式仍在計劃中）

點擊「開啟目錄」按鈕後選擇包含能被解析的純文字檔的資料夾。

![解析檔案](https://tgckpg.github.io/wenku10/en-us/parse-progress.png)

選擇目錄後等待一段時間（或快或慢，取決於其中的檔案數），會顯示出所有檔案。點擊其中一個項目即可開始解析程序。

![解析檔案成功](https://tgckpg.github.io/wenku10/en-us/parse-success.png)

若解析成功會出現打勾的標記。恭喜！現在可以開始讀了！接著請參考[書籍資訊](zh_tw-book-info-view)頁面。

有些檔案可能不幸無法被解析。點擊這種檔案會打開原始檔閱讀模式。（雖然還是能讀，但就真的成了一個「唯讀的記事本」了，而且並非所有功能都能使用）

![開啟檔案](https://tgckpg.github.io/wenku10/en-us/parse-invalid.png)

![原始檔檢視模式](https://tgckpg.github.io/wenku10/en-us/source-view.png)

## 匯入 Spider Script

欲匯入 Spider Script 僅需點擊 Spider 操作 -> 匯入 Spider 即可，很簡單。點擊之後會出現一個有蜘蛛圖示的書籍項目，點擊之後就會開始爬取文章——或者也可以說會開始解析。總之最終結果跟剛才相同，接下來的操作同樣請參考[書籍資訊](zh_tw-book-info-view)頁面。

![Spider 項目](https://tgckpg.github.io/wenku10/en-us/spider-item.png)

[wenku10-samples](https://github.com/tgckpg/wenku10-samples) 中也有 Script 範例。若想自製 Script ，請參考[Spider 章節（英文）](en-spider)。

## 叫出書架

書架是用於標記書籍的基本資訊，並將這些資訊保存至檔案中。保存之後可以將這些檔案同步上 OneDrive。即使書籍的原始檔不復存在，書架上的書也會一直存在，直到被手動刪除。

要將書籍放上書架只需要右鍵點擊書籍，然後選擇將其放上書架即可。當書籍被放上書架後，書籍圖示上會出現一個心型標記（如下圖），表示這本書在我的最愛中。

![我的最愛](https://tgckpg.github.io/wenku10/en-us/favourite.png)

