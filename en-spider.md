# Spider

* Spider is a macro that tells wenku10 how to crawl web pages and pack them into a book.
* You can find samples under the [wenku10-samples](https://github.com/tgckpg/wenku10-samples) project. Submission are welcome.
* There are 4 types of action in crawling:
   1. URL Definitions
   2. Find & Filter
   3. Marker
   4. Info extraction

## Scripting Guidelines
Let's talk about the basics of the spider editor.

### Spider Editor
![Spider Editor](https://tgckpg.github.io/wenku10/en-us/spidercontext.png)  
Enter the spider editor via the context menu shown from above  

![Spider Editor](https://tgckpg.github.io/wenku10/en-us/spidereditor.png)  
There are 3 sections in the spider editor:
   1. Top menu
   2. Steps view
   3. Action Log

#### Top menu
![Top menu](https://tgckpg.github.io/wenku10/en-us/spider-top-menu.png)  
From left to right, the controls are:

   1. Step select
   2. Create the selected step
   3. Test run
   4. Open script
   5. Save the current script
   6. Save the current script as...


#### Steps view
![Basic steps](https://tgckpg.github.io/wenku10/en-us/basic%20steps.png)

Steps view provides a way to visualize the crawling procedures. Each step has its own action. But there are 4 actions that is likely used frequently.

##### URL Definition - URL List / URL Generator
![URL List](https://tgckpg.github.io/wenku10/en-us/urllist%20dialog.png)  

URL list is a list of Url definitions than performs the download action base on the parameter given or defined in this step. It passes the downloaded contents to the next step.

Arguments:
   1. Incoming: If checked, this step received parameter passed from previous step as it's Url.
   2. Prefix: All url ( incoming / defined ) are prefixed with this text
   3. URL: The web page url

![URL Generator](https://tgckpg.github.io/wenku10/en-us/url generator.png)

URL Generator differs from general text enumerator. It is not about setting a range of characters and then let the computer generate the URLs for you. It is in fact, a crawler the crawls against the page content and determine whats could be the next URL based on that content.
  
Arguments:
   1. Incoming: If checked, the entry point will be the parameter passed from the previous step. Entry point defined here will be ignored.
   2. Entry point: The starting point of stepping procedure
   3. Continue if matched with Url: The matched pattern of given regular expression. It's matches will become the next url to download. ( Multiple patterns could be defined but only the first match will be passed as next URL. The rest act as a condition to continue. )
   4. Stop if: Stop stepping if any of the defined pattern matched
      1. "2"： Skip the first match, useful for excluding the entry point matches
      2. "X"： Discard the unmatched, useful for discarding the stopping point

