Line Number | Line Content                                                 | Most Repeated Words  | Maximum Count of Repeated Words 
:----------:|--------------------------------------------------------------|:--------------------:|:------------------------------:
     1      | This is a really really really cool experiment really        | "really"             |               4                
     2      | Cute little experiment                                       |                      |               0                
     3      | Will it work maybe it will work do you think it will it will | "it", "will" *       |               4                

* **Line 3** => **"will"** repeats 4 times, because all words should be all lower case (the first "Will" becomes "will"); and **"work"** appears only two times, so it is not between the most repeated words.


1. **highest_wf_count** => "Maximum Count of Repeated Words"
2. **highest_wf_words** => "Most Repeated Words"
3. **highest_count_across_lines** => the highest number among "Maximum Count of Repeated Words"
4. **highest_count_words_across_lines** => an array of LineAnalyzer objects that have **highest_wf_count** attribute equal to **highest_count_across_lines** (see the [explanation about `highest_count_words_across_lines](https://github.com/jhu-ep-coursera/fullstack-course1-module2/wiki#q-why-do-i-get-a-nomethoderror-highest_wf_words)