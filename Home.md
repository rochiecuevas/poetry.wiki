The idea to use natural language processing (NLP) in attempting to understand poems was inspired by my difficulty in finding the meaning of particular poems I've encountered over the years. By determining keywords and predicting sentiments, I assume that I can make a prediction about what a poem is about.

The deployed website is basically a dashboard consisting of two sections:
1. **Poem analysis.** Two dropdown buttons are provided to allow the reader to select a poet and a poem. Information about the selections is placed onto three columns. The leftmost column is a table containing information about the selected poet (average length of poems, average lexical diversity) and the selected poem (publication year, poem length, lexical diversity, and sentiment prediction). The middle column displays the text of the chosen poem (the formatting may be a bit different from the original). The rightmost column shows a graph of the top five keywords for the selected poem based on their TF-IDFs.

![poem_info](https://github.com/rochiecuevas/poetry/blob/master/static/images/fig1.png)

2.  **Comparison of poets' works.** An image of the keyword network shows the most important keywords among the poems and how they are linked together through co-occurrence. Three static bar graphs compare poem lengths, lexical diversities, and sentiments among the three authors.

![poet_info](https://github.com/rochiecuevas/poetry/blob/master/static/images/fig2.png)