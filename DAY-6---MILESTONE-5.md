# Updates and Changes:
Today is Thu, May 14, and I have made some new changes and updates on the dashboard website.

I have found a source of data from an API provider called RapidAPI, and what's special about it is that by attaching the API to my code, it renews the data every ten minutes.

## HTML:
-Updated new data for the map
-Created a bar that shows the total cases, total death, recovered, new cases, and new death 

## CSS:
-Changed the background scheme, new colors, and alignments.
-Polished the new data bar on the home page, and positioned it to fit the format of the page

## JAVASCRIPT:
-Made new fetching data function for the data bar, and how it works is that it starts off by getting the data from the API, then it turns the data into a JSON format so it could be used for javascript, and finally, it links these numbers to the variables in the HTML page by using "getelementbyid" so it would show as the output in the actual data bar.

