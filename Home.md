Welcome to the WebDev-Summer1-FinalProject wiki!

Team Members:

Amit Raul(raul.am@husky.neu.edu)

Bhushan Mohite(mohite.b@husky.neu.edu)

# Research

Project Ideas


1. Music Library:

Problem statement:
Gone are the days when people like to carry their music on device. Today, music streaming services like Spotify, Saavn, Apple music etc. are are making a fortune by providing these services to the users on the go. One thing common at the core of these services is their music libraries with millions of songs available to multiple users for access from any corner in the world. In this idea, we would like to model such a music library to store songs and playlists.

Target audience:

Users - use the service for accessing music.
Artists - use the service to make their music available to users.


Data Source:

Spotify API for developers:
https://beta.developer.spotify.com/documentation/web-api/


Domain Objects: 
	-> Songs 
	-> Playlists 

Users:
	-> Admin
	-> Anonymous User
	-> Premium User(can create Playlists/Artists)
	-> Artists
	-> Followers(Can only follow playlist)




2. News Summarizers:

Problem statement:
In this busy and fast world it is very time consuming to read and follow news from around the globe. News summarizer like 'In Shorts' comes in handy to summarize news in fewer words to give an overview of the entire news article. In this idea, we plan to work on a news summarizing application which collects data from directly from a feed and categorizes it into various topics. If time permits w would also like to work on our own implementation to work on the logic to retrieve a summarized version of the news from well known news sources, although we are only being ambitious about this part of the implementation.

Target audience:
	-> Readers
	-> Editors
	-> Advertisers

Data Sources:

https://github.com/feedbin/feedbin-api

https://github.com/toddmotto/public-apis#news

Implementing logic for summarization:
https://market.mashape.com/textanalysis/text-summarization

Domain Objects:
	-> News Article
	-> Categories

Users:
	-> Admin
	-> Anonymous Reader
	-> Premium Reader(can review/comment/share articles)
	-> Editor (can edit articles)
	-> Sponsor(for some news/advertisement)





3. Movie Library:

Problem statement:
Services like Netflix, Hulu etc. are are replacing the traditional cable services by providing video streaming services to the users on the go. One thing common at the core of these services is their video libraries with millions of movies and videos available to multiple users for access from any corner in the world. Building up on this idea, we would like to model such a movie library to store movies and videos.

Target audience:

Users - use the service for accessing movies and videos.
Production houses - use the service to list their TV serials and movies on to the platform.
Directors - use the service to list their and movies on to the platform.


Data Source:

https://www.themoviedb.org/documentation/api


Domain Objects: 
	-> Movies 
	-> Episodes
	-> TV Series' 

Users:
	-> Admin
	-> Anonymous User
	-> Premium User(can create playlists)
	-> Director
	-> Productions
