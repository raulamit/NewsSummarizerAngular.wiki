### Users to users
The application allows a reader to follow another editor. He can also review summaries posted by an editor. Also advertisers can post ads to the system. These ads are modeled as Ad-summaries in our system. And these ads can also be reviewed by the reader.
![Users to Users](https://github.com/mohitebhushan/WebDev-Summer1-FinalProject/blob/master/UML%20Diagrams/user-user%20sequence%20diagram%20.png)

### Users to domain objects
Here, editor finds a news and writes a summary for the same news. Also Advertisers can post Ad-summaries to our system. These both kinds of summaries can be reviewed and read by the reader actor.
![Users to domain objects](https://github.com/mohitebhushan/WebDev-Summer1-FinalProject/blob/master/UML%20Diagrams/User-Domain%20Sequence%20Diagram.png)

### Domain objects to domain objects
Every news article that we associate in a system can have a summary which we refer to as Article Summary. Summaries can be created update or deleted for a news article. A summary can have reviews and these reviews can be created, updated or deleted.
![Domain objects to domain objects](https://github.com/mohitebhushan/WebDev-Summer1-FinalProject/blob/master/UML%20Diagrams/Domain%20to%20Domain.png)

### System to an external REST API
The news articles in our systems are fetched from an external API. Hence whenever an actor wants to search news, we fetch the concerned data from an external API. Also, when a reader wants to read a source for a summary we fetch the concerned news from an external API and display it on our system.
![System to an external REST API](https://github.com/mohitebhushan/WebDev-Summer1-FinalProject/blob/master/UML%20Diagrams/Ssystem-External%20API.png)

### UML Class Diagram
This is the class diagram representing different relationships between user-user, user-domain_object and domain object - domain_object.
![](https://github.com/mohitebhushan/WebDev-Summer1-FinalProject/blob/master/UML%20Diagrams/Project%20UML.png)