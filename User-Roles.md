# User Roles

User Roles *

ROLE1: alice/alice, ROLE2: bob/bob, ROLE3: charlie/charlie, ROLE4: dan/dan, ADMIN: admin/admin
EDITOR, ADVERTISER, READER 

Project User **ROLE 1: alice/alice** (username/password) : **EDITOR**
Alice is registered as an Editor. Only an editor can navigate to the news News Editor tab. This is where editor gets a list of latest news from Guardian api in real-time. Editor can click on any of the listed news to write summary for that particular news. The summary editor opens where editor can choose to navigate to the actual news source, which opens in a new tab. In the summary editor, the editor can copy the image link address from the source, write a short summary for the news and the desired title. Editor can save the current summary and move on to the next one.

Project User **ROLE 2 bob/bob** (username/password) **ADVERTISER**
Bob is registered as an Advertiser. Only an advertiser can navigate to the news Ad Editor tab. This is where advertiser can create advertisements to be included in news rendered on summary explorer. Advertiser gets a default template for the app preloaded with data(this ensures no user training is required for a user like advertiser to create simple ads, unlike editor). The created ad preview is rendered below the ad editor to give a visual overview of how the ad will render on the summary explorer. Advertiser can save the ad and move on to create another ad.

Project User **ROLE 3 charlie/charlie** (username/password) * **READER**
Charlie is registered as a reader. Reader consumes news summaries and advertisements created by editors and advertisers. Once the reader logs in, he can either explore the news or go to favorites tab to follow or unfollow editors. In the explorer tab, reader would be provided with news created by editors followed by the reader. News and ads are scrambled randomly to be displayed to the user. Reader can then comment/review news summaries. Reviews are anonymous.

Project Admin User admin/admin (username/password) * **ADMIN**
Administrator can login to the application for user-admin controls. Once logged in the admin can open the admin page from the profile page. On the admin page the admin gets a list of users with all their details. On this page the admin can perform all the CRUD operations. Admin can also search user by username by entering full or part of the username in the test box under username and clicking on the search icon.