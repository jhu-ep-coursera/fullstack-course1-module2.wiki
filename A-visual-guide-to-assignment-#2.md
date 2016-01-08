|         | Line Number | Line Content                                                 | Most Repeated Words | Maximum Count of Repeated Words |
|         |-------------|--------------------------------------------------------------|----------------------|---------------------------------|
| Content |      1      | This is a really really really cool experiment really        | ["really"]           |               4                 |
|         |      2      | Cute little experiment                                       |                      |               0                 |
|         |      3      | Will it work maybe it will work do you think it will it will | ["it", "will"]*      |               4                 |

*Line 3 => "will" repeats 4 times, because all words should be all lower case (the first "Will" becomes "will"); and "work" appears only two times, so it is not between the most repeated words.