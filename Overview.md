Kryptedauth is a central authentication service for an online gaming community. The goal is to create a central location that will link all of our services to a single user and update their permissions and roles based on the games that they play.

Our services include,
* Discord - An online messaging platform, like IRC.
* Discourse - An online forum platform.

Both of these services have *groups*, which users are placed in. Our authentication service will sync those groups, and maintain user roles and permissions. 

Alongside authentication, Kryptedauth provides an EVE Online auditing and human resources platform. Our community is a closed community, and users are required to apply to join. Our platform will allow users to attach their in-game characters, and scrape their in-game character data so that we can learn more about them, and if they are fit for our community.

**Examples**
1. Joe has an account on our central authentication service. He plays the game EVE Online, and is in our in-game group. Joe will be able to link his EVE Online account with our service, which will automatically assign Joe the "EVE" role. When he leaves our in-game group, his roles will be revoked.

2. George would like to apply to our community. He applies through Kryptedauth, and our recruitment team are able to learn more about him and set up an interview.

**How does it work?**
Kryptedauth has a large number of integrations with different APIs, such as EVE Online, Discord, and Discourse. It is constantly interacting with these APIs to complete its task.