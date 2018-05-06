# Google Custom Search
`2.2.6t+` `1.1.0p+`

Since the free tier of Bing Image Search is not available in MS Cognitive Service anymore ( needs azure and money ). So we'll be using google from now on.

### Setting the API Key
The API Key should appear as follow:
```
cx=1234567%3Auhhk-ugg&key=ABCDEFGH
```
Where `cx=<ENGINE_ID>&key=<API_KEY>`, value of `cx` should be URL encoded.

### Getting an API Key
1. Get a key from [here](https://developers.google.com/custom-search/json-api/v1/overview)
1. Create a Custom Search Engine from [here](http://cse.google.com/create/new)
    1. Enter `example.com`
    1. Save
    1. Go back and edit
        1. Turn on `Image Search`
        1. Sites to search - The entire web
        1. Remove `example.com`
        1. Get the `cx` under *Details* section

All Done!

# Microsoft Cognitive Service ( MCS ) [ Deprecated ]
`1.9.4t - 2.2.5t` `v1.4.1b+` `v1.0.0p - v1.0.7p`

The primary objective for integrating MCS is finding missing cover from books.
Default keywords for finding covers is "< Book Title > < Author >".

You can change the keyword used to find this cover by pressing the bing button.

### How to get an API key?
1. Goto [MS Cognitive Serivce](https://www.microsoft.com/cognitive-services/) website. Choose "Get started for free". Follow the instructions.
2. After the email is verified. Request a trial for "Bing Search - Free".
3. Copy the API key under Keys column.