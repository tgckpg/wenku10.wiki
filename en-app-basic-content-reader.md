# Content Reader
You'd probably spent most of the time in here. So I'd spent most of the time coding and designing this interface more than other pages. But it is just a single point of view that only suited for me. Thus you opinion becomes important. Please give suggestion by opening an issue. Most appreciated.

![Content Reader en](https://tgckpg.github.io/wenku10/en-us/content-reader.png)
Horizontal layout

![Content Reader js/zh](https://tgckpg.github.io/wenku10/ja/content-reader.png)
Vertical layout

The layout of the Content Reader is, automatically determined by the locale you used. So if your language is generally written in horizontal. It displays horizontally. However, if you prefer the other way around. This settings could be changed later in Settings -> Layout -> Content Reader.

## Main menu
The first thing is the main menu. Most navigation are done in here. There are two ways to call out the menu.

1. By dragging the edge from right to left
2. By double tapping/clicking the screen

### Menu buttons
I am so lazy so I don't wanna capture each button by hand. So just look at the image above. I'll list them each from top to bottom:

1. Table of contents - This is the default view
2. [Custom bookmarks](#custom-bookmarks) - The bookmarks can be accessed here
3. illustrations - View the illustrations contained within the contents
4. Reload - reload this content, that means re-download and re analyze this chapter
5. Go to top - Go to the top of the page
6. Go to bottom - Go to the bottom of the page
7. [Scrolling inertia](#scrolling-inertia) - click to enable/disable the scroll inertia, the default value is layout dependent
8. full screen - toggle full screen, PC only
9. [Settings](#settings) - this is a shortcut to Settings -> Themes -> Content Reader. Changes here will be reflected immediately

## Paragraph Context Menu
The context menu of the paragraph currently holds 4 items:

1. Copy - Copy the entire text of this paragraph
2. [Search words](#search-words) - Search words in this paragraph for installed dictionary
3. View horizontally - view this text horizontally, which is useful only on vertical layout.
4. [Add Bookmark](#custom-bookmarks) - Create a custom bookmark

## Functions
Here's this list of feature that I feel the need to explain:

* [Keyboard navigation](#keyboard-navigation)
* [Scrolling inertia](#scrolling-inertia)
* [Episode stepper](#episode-stepper)
* [Search words](#search-words)
* [Custom bookmarks](#custom-bookmarks)

### Keyboard Navigation
In PC, you can navigate the content by keyboard, here's the list of the command:

```
Enter                 Start Reading ( EpStepper only )
J/K                   Next/Previous paragraph
Shift + J/K           Scroll Down/Up
: / `                 Call out the main menu
H / L
    or                Next/Previous Chapter
Shift + Left/Right
Esc / Backspace       Go back to the previous pages
```

Suggestions are welcome!

### Undo button
![Undo button](https://tgckpg.github.io/wenku10/en-us/undo-button.gif)
The primary pupose of this button is to undo the "Go to top / bottom" action as you accidentally clicked and lost your way through the content. How convenient!

Undo button will appear when you tap / hover on the top right corner of the Content Reader. It will also appear for a while when you clicked tho "Go to top / bottom" button.

### Clock
![Clock](https://tgckpg.github.io/wenku10/en-us/clock.gif)
Displays the current time. In mobile, there will also be a battery arc which represents the remaining battery.

### Scrolling inertia
Scrolling inertia is sometimes called smooth scrolling in web design. But if you are not familiar with that term. It is a scrolling effect that keeps scrolling a bit more after you stop scrolling physically. I'd explain this better by showing you an animated gif:

With inertia:

![With inertia](https://tgckpg.github.io/wenku10/en-us/inertia-yes.gif)

Without inertia:

![Without inertia](https://tgckpg.github.io/wenku10/en-us/inertia-no.gif)

In any UWP apps this inertia thing is enabled by default. The reason I made this button is because sometimes in mobile device the touch is getting too sensitive thus making it hard to scroll over the content.

### Episode stepper
When you click the "back" button ( or Backspace on keyboard ) in Content Reader, you are bought to an interface that allows you to step through next/previous chapter by swiping left / right. Because of technical issues, I couldn't apply gesture on this page ( conflicts with the current UI components ). So this is a trade off for the swiping gesture.

![Episode Stepper](https://tgckpg.github.io/wenku10/en-us/episode-stepper.png)

Here you can navigate through either Volume or Chapter. To go to the next volume just swipe the top title to the left/right. To swipe through chapters just swipe the big rest of the area or click that chapter title.

### Search Words
Currently the dictionary is only supporting EBWin's CATALOG format dict. I am not planning to implement other format. ( ain't nobody got time fur that? ) But you are welcome to create your own implementation or submit merge request. Your name will be credited.

For dictionary usage, please head to [EBWin](en-ebwin) section.

### Custom bookmarks
You can set a custom bookmarks via Paragraph Context Menu by either right clicking or press and hold a paragraph.

![Bookmark contextmenu](https://tgckpg.github.io/wenku10/en-us/bookmarks-context.png)

A bookmark dialog will popup once selecting Add Bookmark. It is recommended to set the name of the bookmark here as the default name is the whole paragraph, which sometimes the paragraph might be too long to display. But we could be more creative than that right? You may use it as a place to jot notes ...

![Bookmark Dialog](https://tgckpg.github.io/wenku10/en-us/bookmarks-dialog.png)

You can also set the color of the bookmark here. Which would that be displayed with the paragraph's heading.

![Bookmarks](https://tgckpg.github.io/wenku10/en-us/bookmarks.png)

Aaaand that's the end of the basic navigation! For more customization please head to the [Settings](en-appset) section.
