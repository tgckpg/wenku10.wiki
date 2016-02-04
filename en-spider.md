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

### Advanced scripting
For other unmentioned procedures, please head to [Advanced Spider](en-spider-advanced) section.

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

##### URL Definition - URL List
![URL List](https://tgckpg.github.io/wenku10/en-us/urllist%20dialog.png)  

URL list is a list of Url definitions than performs the download action base on the parameter given or defined in this step. It passes the downloaded contents to the next step.

Arguments:
   1. Incoming: If checked, this step received parameter passed from previous step as it's Url.
   2. Prefix: All url ( incoming / defined ) are prefixed with this text
   3. URL: The web page url

#### Find and replace - Finder
This step cannot operate by itself. It must take the parameters passed the step from ahead.

![Find and replace](https://tgckpg.github.io/wenku10/en-us/find.png)

There are 2 modes available in this specific step:
   1. Match： Takes the matched pattern
   2. Replace： Replace the content

Here's an illustration to give you the gist of it：
![Find modes](https://tgckpg.github.io/wenku10/ja/modeexp.png)  

#### Mappings - Marker
This step constructs the table of contents. And cannot operated by itself.

![Mappings](https://tgckpg.github.io/wenku10/en-us/marker.png)  

This step is a bit complicated. It is easier to explain using the following diagram.

![Marking process](https://tgckpg.github.io/wenku10/ja/markingprocess.png)  
A container will be initialized once this step is created. The mapping procedures will then used the defined pattern to place the relative Volume / Chapter titles and its parameters on it. Let's call this the TOC Container.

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
