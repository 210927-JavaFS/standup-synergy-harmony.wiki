**Day 1**

Acosta, Alejandro - Took quiz, did 1 on 1, and QC. Planned structure for project1 based on fullstack demo. 

Bosley, Tim - I tried to work maven from the command prompt only (without GUI) and that turned into a 6 hour ordeal.

Tubig, Ervie - Implemented full-stack functionality of viewing past requests and creating new requests for standard employee use-case for ERS system. Still needs to be tested and completely input validated. Made a navigation bar CSS style and other element styles to be used through out the entire application.

Wood, Phil - began writing tests for the Service Layer for project 1. Studied for QC and the Quiz.

Ramos, Rhon Vincent - Wrote the models for project 1.

**Day 2**

Bosley, Tim - Got Fired!

Wood, Phil - finished writing tests for service layer. was having trouble connecting to DB but rewrote config file and now my invoice table is being saved. However users table isn't being saved and I'm getting weird sql errors when connecting to db. Decided to save current project in a new branch and reset main branch to init. Gonna build again using Spring Tool Suite cause I was building using VS code and VS seems to not automate all the dependencies and what not like Spring does when building.   

Buckner, Michael - finished functionality for all layers of project. Beginning to work on css and appearance for project. Beginning to write unit tests as well. Studied notes over Angular.

Tubig, Ervie - Began work on manager front-end functionality. Manager home page displays all requests in the database (will change this to only display pending requests) which can be clicked on and will redirect to a page that will give the manager the functionality of either accepting or denying the request. Also explored user authorization for server-side HTTP handlers, ended up using session attributes to control access to particular handlers. 

**Day 3**

Buckner, Michael - Worked on css for project and studied notes over Angular. Working on unit testing on project and planning to host app on EC2 and to try to figure out use s3 bucket for static pages.

Wood, Phil - ran into issues logging in and adding invoices to website. decided to run Tim's fullstack app to understand how everything works better. Experimented with postman and successfully posted login creds and a new home. 

Tubig, Ervie - Completed manager user functionality. Manager home page now only displays a table of pending requests which they can hover over each row and click to navigate to an approval form page for that request. Manager also has access to view all non-pending requests which can be filtered by via select bar. All of the functionality for project 1 is now complete. Will now start working on unit testing of service layer and general code clean-up/testing.

Ramos, Rhon Vincent - Wrote the various controllers for project 1 as well as begin the front-end portion.

**Day 4**

Wood, Phil - completed the html/css for project1. The user interface should be complete. Now just have to tie in back end java with front end javascript

Buckner, Michael - Finished css portion of project. Started user testing for the front end of the project and unit testing. Studied notes over Angular.

Tubig, Ervie - Completed unit testing of service layer for the project (~90% test coverage using ECLEmma). Planning on doing general user testing and to clean up any bugs that arise from there.


**Day 5**

Buckner, Michael - Worked on getting Ec2 instance working. Able to access my pages from an ec2 instance server. Finished up kanban board and studied notes over Angular.

Wood, Phil - created html/css/ and some of the js for the project. Passed all my service layer tests. Got table to connect with data from database. Finished filtering the table by status. Having trouble accessing select check box elements in table. 

Tubig, Ervie - Conducted some debugging of the bugs found through user testing. Made sure that additional program information was tracked in logging and tried to get S3 and the EC2 instance running but resigned to just preparing for the QC with studying the Angular notes. Also wrapped up my Kanban board for project 1.
