**Day 1**

Acosta, Alejandro - Studied for qc and studied notes. 

Wood, Phil - implemented getGenres() and getTopArtists() functionality on project. Used the implicit grant flow to create an access token that allows me to access a user (in this case me).

Buckner, Michael - Created methods to get artists and songs from Spotify api through the search functionality and generate valid artist and song ids which can be displayed

McCarty, Felton - Studied for QC. review notes.

Tubig, Ervie - Reviewed notes for QC and generated tables for user account, top genre, and top artist models. Set up basic get, delete, and post requests for these models using Postman.

**Day 2**

Acosta, Alejandro - Helped with backend programming. Made genre service and controller classes. Studied for one on ones. 

Wood, Phil - studied for one on ones. Modified project to display access token in url after redirect/callback instead of displaying the token in the console

Buckner, Michael - Updated home page to dynamically display values for users passed in to user constructors based on user interests and genres. Created login functionality for login page.

McCarty, Felton - review notes videos of how to use angular with Spring Boot.  code review and debugging with group on authorization

Tubig, Ervie - Added in login functionality to the backend that sends an appropriate response based on whether login maps to an account. Added in handlers for adding/deleting multiple artists at once. Minor debugging and error-handling afterwards.

**Day 3**

Acosta, Alejandro - Worked on front end html for getting genres. Solved issues with front end not connecting correctly with my branch. Studied microservices notes. 

Wood, Phil - pretty much completed html/css for friends-page. Connected a call to DB via a button on friends-page to ensure I can grab user ID from page so I can populate page w/users data

Tubig, Ervie - Created discovery function returning list of users sharing the same genre as current user and made adjustments to artist to have their own mapping id to fulfill its one to many relationship with user accounts.

Buckner, Michael - Worked on html/css for home page and friends page. 

**Day 4**

Acosta, Alejandro - submitted portfolio. Finished HTML for getting genres. Studied notes on microservices

Wood, Phil - submitted portfolio. Worked with Michael on the project to get the user page to look nice w/my html/css and to be dynamic w/his js logic

McCarty, Felton - struggling attaching registration component with basic display, used night to understand more about  submission and git hub branching. reviewed backend code from new added methods.

Tubig, Ervie - Implemented sending and persisting images into the database as well as a compression/decompression algorithm to minimize size within database. Tested using Postman.

**Day 5**

Acosta, Alejandro - Finished front end for editing a users genre and registering a users top genres with a checkbox layout. Studied notes for assessments. 

McCarty, Felton -  hard time understanding html in angular  of [ngmodel] binding to front end , group debugging and help for registration component. will use weekend to  understand typescript and angular concepts. group helped identify clarity needed with understanding token and session storage process

Wood, Phil - added match page and login page

Tubig, Ervie - Added in age into account model as well as filter/preference types within account model for more sophisticated potential matches also implemented conversion from byte array into a base 64 image string to be displayed on the front end. Also implemented session persistence between router links to persist logged in user information phasing out the transferservice. Created the matching backend functionality (model, services, and controller handlers). Created an edit page component based off the registration page, populating basic user information and allowing frontend editing.