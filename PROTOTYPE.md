QOTD (QUOTE OF THE DAY) PROTOTYPE:


API:

"They Said So" API

This API is a huge collection of quotes stored in a database. It provides an easy to use REST style API to give access to the data. 

Some of the features include:
	- accessing the "Quote Of The Day" in various categories
	- searching and retrieiving quotes based on author, tags, length etc
	- bulk retrieval of quotes (limit depends on payment plan)
	- enhanced author details (birthday, occupation, etc) for each quote


SEARCH FUNCTIONALITY:

The search feature of this application, given a string input, will return three different entities: quotes, categories, and creators.

The "They Said So" API will be requested to return quotes based on the search input. It will return quotes using the search term by searching its own system by author, by keyword, and by category, returning anything that contains the search term.

In addition, the search function will request the "They Said So" database will return category options based on the search term. This is if the user decides to subscribe to a specific category.

Lastly, the search function will search our own internal database to retreive "creator" users who use the application to send quotes to their followers.

DETAILS RESULTS:

Selecting a quote will provide more details about the quote. At this point it displays the tags associated with the quote in the "They Said So" database.

Example Queries:

Love

1. Search "love"

2. Expect up to 3 quotes to be returned by author, by keyword, and by category.

3. Select any quote. You will see details of the quote that include "tags".

Jesus

1. Search "jesus"

2. Expect up to 3 quotes to be returned by author, by keyword, and by category.

3. Select any quote. You will see details of the quote that include "tags".