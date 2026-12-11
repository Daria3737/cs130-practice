# Is There A Correlation Between Classic Books That Succeed on Gutenberg Versus Those That Don't?

Gutenberg is an online free library, containing over 75,000 ebooks that can be downloaded and enjoyed. While there is a wide range of popularity throughout Gutenberg's library, there are some books that succeed tremendously while others hardly get read. By "succeed," I mean the number of times the books were downloaded, which gives them a higher ranking on Gutenberg; there are books that get downloaded thousands of times, while others aren't downloaded at all. Why is that? 

## Why do some books do better than others? 
This analysis will be looked at through the statistics of the top 1000 most polular books on Gutenberg. There are three main components I want to compare and analyze with the number of times a book was downloaded: The year of publication, understanding of the text, and the sentiment polarity. By delving into each of these topics, we'll gain some insight on why some books are more popular than others.

### Year of Publication
First off, for this data, the year of publication will be of the book editions that Gutenberg has in its library; for some books that were revised at a later date, these publications might not seem accurate to their original. 

I started by creating a scatterplot of the year the books were published on the x-axis while including the number of times the books were downloaded on Gutenberg on the y-axis. This shows us if there is a correlation with when a book was published to how many times it was downloaded.  

![image.png](cs130final_image1.png)

After observing the data, books published more recently seem to have more downloads than books published in earlier years. However, we might not be able to make a strong claim with this data since many books that Gutenberg has have specific editions' publications rather than their original. 

### Understanding the Text
In this section, we'll look at how well readers can understand the material in books. The Automated Readability Index estimates the U.S. grade level needed to understand a text based on word and sentence length, where higher scores indicate more complex reading material. In this scatterplot, the grade level for understanding the text is on the x-axis while the times downloaded is on the y-axis. 

![image.png](cs130final_image2.png)

We can see a decrease in times downloaded as a book's grade level of understanding becomes higher. This can tell us that many readers tend to prefer simpler books rather than denser and higher-level readings. 

### Sentiment Polarity
Sentiment polarity measures the tone that the author uses throughout their book, whether the overall emotions are more positive, negative, or neutral. I used another scatterplot to analyze with a black line through (0,0), which is where a book would be considered to have a neutral tone.

![image.png](cs130final_image3.png)

From the data, it appears that most books have a positive tone to them and thus those are the ones that are downloaded the most. There are however a few that don't seem to be downloaded more than the negative books; with that being said, I think that the tone of the book might not be as important to the reader's interest as its content itself might be. 

## Conclusion

After analyzing the datasets, we can conclude that certain books that rank higher on Gutenberg tend to be neutral toned, easy to read and published in more recent times, considering those published might be revised editions rather than originals. However, we cannot make factual statements regarding their success as a whole nor give a good argument on why some books might not be as successful besides being more complex and older. 

Overall, we would need to do more research to come to a conclusion on why some books do better than others, but on the surface level we can make some connections with a book's year of publication, its cognitive requirements, and its sentiment polarity when comparing to its level of success. 
