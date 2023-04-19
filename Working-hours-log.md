Each time you work on the project, record the date, number of hours you worked, your name, and what you worked on.

|Date|Hours|Team member|What I worked on|
|:----:|:-----:|:-----------:|:----------------|
|01/24|3|Sofia|Checked the boolean search tutorial to remind me what we were doing in the class. Then I did task 1 and task 2. Task 2 is to be completed, when task 5 is done.|
|01/27|2|Maria|Revised the boolean search tutorial, looked at scikit-learn API to include one character words in the results. I first thought that had to do with stopwords but then got it.|
|01/29|4|Pietari|Read book chapter 1, revised the boolean search tutorial. Added try/except block to handle the cases when you enter an unknown word. I couldn't make it work properly with logical operators when the query includes an unknown word. The program now returns ”No matches” whenever the query includes an unknown word.|
|01/29|4|Maria|Worked on sub-task #5 functionality. I think the code works to some extent but I have a feeling this could be done in a more simple and elegant way.|
|01/30|1|Sofia|Task 2 is completed.|
|01/30|20 mins.|Maria and Sofia|Discussed and solved some issues relating to yesterday's code.|
|01/30|3|Maria|Tried to figure out how to make queries of the type "NOT word_not_in_documents" give a 100 % match instead of "no matches".|
|02/01|2|Maria|Added the option to choose between two search methods. Rearranged the code into functions. Left the user interface in main.|
|02/02|3|Pietari|Added tf-idf search functionality.|
|02/04|6|Sofia|Added stemming an exact match search options. Output issues are to be completed.|
|02/05|2|Sofia|Output issues are completed.|
|02/06|3|Maria|Rearranged the code a bit, moved the query loop into the choose search method loop. Tested using different search options.|
|02/06|2|Maria|Continued and made a separate function for printing so that all printouts look the same. Removed overlapping prints.|
|02/07|1|Maria|Looked at this week's material. Added our data to the new flask_search.py file by import. Commented away the text-based UI from the imported file.|
|02/08|.5|Maria|Added separate getter functions for article titles and texts.|
|02/09|8|Sofia|Created html files. Now we have welcome page, page with the search method options and 2 search pages: 1 for Boolean and 1 for td_idf search. But functions in the main code for these pages are not created yet. So program doesn't work with the flask. Will return to this task tomorrow.|
|02/09|4|Maria|Tried to work on the Boolean search not statements and with queries that have no matches in the documents. This was very time consuming. Tested with different kinds of queries with own document sentences.|
|02/10|4|Maria|Kept on working on making more Boolean query options available. Managed to get things ahead some. There is still need for more test queries before it's time to merge the code.|
|02/10|2|Sofia| The functions in the main code for html pages are created. So program works with the flask.|
|02/13|2|Maria|Communicated with our group, familiarized myself with flask and how to show stuff on a web page. Made a branch with a very simple way of showing Boolean search results.|
|02/13–14|6|Pietari|Built on Maria's work and completed the search elements. Used parts of existing code to made it work with stem/exact match search. Also experimented with "Show more" buttons but couldn't make them work properly.|
|02/14|.2|Maria|Fixed the issue caused by one missed "if" in my last minute Jinja fix.|
|02/16|5|Pietari|I wrote a program that extracts the names, ratings etc. of the 250 movies in www.imdb.com/chart/top/, as well as the links to each movie's own web page. I planned that the program would then extract text from the "Storyline" section of each page, and use that text to extract themes for each movie. However, trying to access an individual movie's page gives a 403 Forbidden error.|
|02/17|3.5|Pietari|Wrote a program that extracts the "Plot" section of a Wikipedia article and extracts themes out of it.|
|02/18|2|Pietari|Made a theme-extracting version of our flask search program.|
|02/18|3|Maria|Started working on plots|
|02/19|6|Maria|Continued working. All in all, changed the code so that we now extract only five themes per article and the extraction and plot is only done for the first three search results. This makes the program faster. Made the function that makes the plots based on the extracted themes and stores them in static. The plots show the five extracted themes of top three search results. That is why the program doesn't remove plots. Later, we could write a function that checks whether the plot for an article already exists in static.|
|02/20|15 mins.|Maria|Made plot labels look better|
|02/20|2|Maria|Tested the index_documents_from_text_file with the 1000 articles. Modified the regular expression to catch all the article titles. The code used for comparison with the text file is in a separate branch. Made the appropriate correction directly to main.|
|02/20|1|Everyone|Planned the final project.|
|02/21|5|Sofia|Was trying to make links for each article so by clicking on the link you can see all the content. Did not work out. Next week Maria will try to finish the idea with the links.|
|02/21|2|Maria|Made some plots show on the page, removed extra space from article titles.|
|02/22|4|Sofia|Was working on removing names from articles so that I can add this code to the final project for doing theme extraction. Did not finish to to that.|
|02/23|1|Sofia|Finished and puled to the adding_plot branch the code that removes names from the articles. When we have text from IMDB, I will put this part of code to the main program for our final project.|
|02/23|5|Maria|Worked on setting up UI. It has been challenging to pass the info needed to the dynamic movie page.|
|02/23|5|Maria|Continued setting up UI with toy examples for documents. Made a Movie class in order to more easily handle creating dynamic, individual movie pages. In the end got the individual movie pages working with toy examples.|
|02/24|2|Maria|Fixed a problem with imports caused by a file being named __init__.py. Created a separate file for our functions. Added imports to the flask file and the function file. The program layout can now be used.|
|02/25|2|Pietari|Tried to make the IMDB text mining program extract a movie's storyline and link to synopsis page, but didn't manage to make Beautiful Soup find the right tags.|
|02/25|2|Sofia|Managed to sort movies by its rating. In future this code will be added to the main program to sort results by rating.|
|02/26|2|Maria|Added buttons to index.html. With these, the user can choose between search methods.|
|02/26|3|Pietari|Made the mining program extract text from a movie's plot page rather than the movie's main page. Stored movie synopses and themes in text files.|
|02/26|2|Sofia|Found the problem, why synopsis can’t be expected from each movie page. Manage to solve the problem for 45 movies, so for this moment we have 45 extracted synopsis.|
|02/27|12|Maria|Worked on layout, communicated with group, made things visible on the webpage, fixed issues, included Sofia's code to extract themes, added theme plot to movie page. Experimented with highlighting the search word.|
|02/27|8|Pietari|Worked on search functions, stored movie data in a text file, communicated with group, fixed problems.|
|02/27|10|Sofia|Fixed extracting and decoding problem. Manage to extract synopses from 179 URLs out of 250. Extracted summary text from those urls, that do not have synopsis. Added function that removes names from the synopses for theme extraction.|
|03/02|5|Maria|Improved error handling on the search, added a show all movies button, worked on highlighting the query words. Ended up showing these on the result list instead of individual movie page.|
|03/04|9|Sofia|Manage to extract synopsis from leftover urls. Also extracted small summary text for each of movie. It will be shown in result page. Also extracted pictures URLs from movie pages in IMDB. Those pictures will be added to the individual movie page. Tried to add them in the function and flask program, but haven’t checked yet how this works.|
|03/07|3|Pietari|Diagnosed and fixed an IndexError in extract-all-texts branch. Also fixed a NameError and encoding error.|
|03/08|4|Pietari|Added informative text to the user interface. Removed tags from synopses. Made themes shown in search results and movie pages. Initially wrong themes were shown for the movies, which was a result of proper name removal having meddled with some of the <(/)synopsis> tags. I fixed the problem by modifying regex so that it also recognizes the broken tags.|
|03/10|2|Sofia|Added stemming and exact match search options in the program.|
|03/10|2|Maria|Adjusted layout, made a preliminary show more option for individual movie page, did some debugging.|
|03/10|2|Maria|Found the reason for Boolean search not working and fixed it. Made highlighting work for searches with more than one search words as well as taking into account uppercase words.|
|03/10|.5|Pietari|Fixed code so that it gets themes for all 250 movies|
|03/10|2|Sofia|Started writing documentation. Tried to fix decoding issue, did not have time to finish.|
|03/11|3|Sofia|Made a python program that can define the encode of the text in the file with chardet python library. Changed encode to the right ones in the main program. Fixed summary extraction issue. Added picture links to the data. Continued writing the documentation.|
|03/11|1.5|Maria|Looked for and  fixed the issue with movie image not showing. (There are extra quotation marks in the file.) Show the image on the individual movie page.|
|03/11|2|Maria|Made a bubble plot to better show the relevancy of a theme. Added this to the movie page. (For this I modified an example from matplotlib.pyplot documentation to serve our needs.) Added line breaks to plot labels to make them easier to read. Made highlighting of search words word boundary sensitive. |
|03/11|2|Sofia|Extracted another photo links from IMDb with better quality photos. Made photos look better in the individual movie page. Continued writing the documentation.|
|03/12|5|Sofia|Wrote the documentation. Added the instruction to the layouts. Added the documentation to the README.md file.|
|03/12|3.5|Maria|Fixed issues with highlighting search words in stemmed search. Added to the documentation. Fixed a typo. Modified the individual movie page so that movie themes are only shown in the bubble plot.|
|04/18|1|Pietari|Worked on multiword boolean search. Communicated with group.|
|04/19|8|Pietari|Enabled multiword search for both boolean and tf-idf search. Communicated with group. Removed "re" from requirements.txt. Added information about multiword search to the web page's instructions as well as the readme.|
|||||

