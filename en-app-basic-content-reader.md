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

#### Search Words
Currently the dictionary is only supporting EBWin's CATALOG format dict. I am not planning to implement other format, ain't nobody got time fur that? But you are welcome to create your own implementation and submit merge request. Your name will be credited.

For dictionary usage, please go to the [EBWin](en-ebwin) section.

#### Custom bookmarks
You can set a custom bookmark via paragraph context menu, that is, by right clicking/press and hold a paragraph.

![Bookmark contextmenu](https://tgckpg.github.io/wenku10/en-us/bookmarks-context.png)

After that a bookmark dialog will popup. It is recommended to set the name of the bookmark here as it is default to the whole paragraph, which sometimes the paragraph itself maybe too long to display. But we could be more creative than that right? Try using it as a place to jot notes... I don't know. May be what you think about this paragraph?

![Bookmark Dialog](https://tgckpg.github.io/wenku10/en-us/bookmarks-dialog.png)

Oh right, you can also set the color of the bookmark here. Which would that be displayed with the paragraph's heading.

![Bookmarks](https://tgckpg.github.io/wenku10/en-us/bookmarks.png)

Aaaand that's the end of the basic navigation! For more customization please head to the [Settings](en-appset) section.