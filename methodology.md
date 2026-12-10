## Data Source(s):
- corgis datasets project [classics.md](https://corgis-edu.github.io/corgis/csv/classics/)

  
## Data Preparation/Cleaning:

- renamed bibliography.title column to bibliography_title

- renamed metadata.downloads column to book_downloaded

- plotted the times a book was downloaded compared to its ranking on Gutenberg as a scatterplot

- renamed bibliography.author.birth column to bibliography_author_birth

- organized the bibliography_author_birth column to only those that were born after 1900

- renamed metadata.rank column to rank_on_Gutenberg

- renamed bibliography.publication.year column to publishing_year

- renamed metrics.difficulty.automated column to understanding_text

- renamed metrics.sentiments.polarity column to sentiments_polarity

  

## Assumptions:

- When using the published by year data, I was hoping that this would give the original publishing year. However, in the file's description it said that the publication years in the column were for that specific edition of the book; in other words, if the book was changed after it was originally published and Gutenberg has this new copy, its publication year would be inaccurate. I had to make sure to include this detail in my article, both in the initial analyzation and in my conclusion

- The data for the sentiments_polarity was initially centered at 0 and because the stats were all decimals, I thought about changing the numbers to a whole to clean it up. I ultimately decided against it since 0 being a neutral tone was the most clear to understand; less than that, the book had a negative tone, more than that, the book had a positive tone


## Limitations:

- I wanted to make a graph to see the correlation between the number of times a book was downloaded vs. its publication year, but when I put in classics.csv into my coding, there were only 20 out of the 38 columns visible, and the one I needed wasn't one of the ones I was given; I could still access the data I needed, but couldn't through the DataFrame and so had to blindly change names and use it without seeing it organized in a DataFrame

- I ran into the same issue when accessing the sentiments_polarity column, where I couldn't see it in the DataFrame yet could access it when renaming and turning its data into visuals

- I originally wanted to use the data of the book author's death to see if there was a correlation with it being published after they passed, if it was successful during their life or only afterwards, etc. However, I couldn't use this idea since so many of Gutenberg's books were revisions that had later publication dates that would be inconsistent with comparing their author's deaths

- I wanted to use a histogram on one of my visuals but still needed that aspect of comparing with a second component. Due to my limit of understanding as well as not wanting to overcomplicate a graph, I decided to use another scatterplot, this time with a vertical line to add more detail and variety
