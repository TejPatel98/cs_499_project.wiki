### 9.11.19
* Initial Meeting with client
* Project will be built in PHP
> After meeting with our client it is clear that there is some financial concepts behind trading options that will have to be learned to implement this project. Client has asked the project use PHP, so I will need to learn this. 

***


### 9.13.19
* First meeting with team to discuss project w/o client
* Contributed to discussion of User Stories
* Will need to setup development environment for project
> Discussing the project, we all made sure we agreed on what the big user stories will be. Everyone seems to be on the same page as far as what is expected of the project.

***

### 9.16.19
* Installed VirtualBox and Vagrant on local machine
* Reached out to James to setup ssh keys to get access to the CodeCommit repository
> Tom will be helping to configure VirtualBox and Vagrant.


***

### 9.23.19
* Everyone on team now has development environment setup
> The project plan is longer than I anticipated. Will meet again tomorrow to start. 


***

### 9.24.19
* Met with Josh and Tej
* Worked on the project plan
> Made significant progress on requirements document. There are some discrepancies as to how the project will get the options for the project. Will be able to clear this up in the biweekly meeting with Don tomorrow.

***

### 9.25.19
* All met with client
* Discussed the project plan. 
> We will be sending a copy of the requirements document to James once finished to ensure we are on the right track with what is expected of the project.

***

### 10.4.19
* Started reading into PHP
> The back-end of our project will be in PHP so it is vital to learn. The syntax seems pretty similar to C/C++ Will be able to use knowledge of HTML, CSS, & Javascript for any front-end development. 

***

### 10.9.19
* Met with team to begin architecture assignment
* Completed high level design and began the document
> Midterms are the next couple of weeks, so it will be hard to spend a lot of time on coding the project.
 
***

### 10.17.19
* Completed the architecture assignment
* Put presentation together.
> Our group won't present until Wednesday 10/23 so we will need to meet again to practice

***

### 10.22.19
* Practiced architecture presentation
> I will be presenting on the user interface portion along with the current state and future plans of the project. Now that the requirements and architecture have been worked out I will be able to start implementing some of the user stories.

***

### 10.28.19
* Met with team to discuss current state of project
> Tom has put some examples together that will make implementing features in PHP easier. I will likely be working with Josh to improve the user interface.

***

### 10.30.19  
* Met with client  
> Updated client with where we are now regarding project progress. We decided to begin meeting weekly. James is supposed to give us a query to use to get options data.

***

### 11.2.2019  
* Met with team at library.  
* Discussed back-end logic for purchasing stocks 
> Still waiting for James to get us the query. Researched possible javascript libraries for graph. ChartJS seems to be a popular library and will likely go with this.  

***

### 11.6.19  
* Met with client
> Showed the client the current state of project.  

***

### 11.10.19  
* Met with team at the library  
* Worked with Josh to develop bare-bones results page. This consisted of a line chart from the ChartJS library.

### 11.11.19
* Implemented stock ticker tape, added ODDS branding, cleaned up navbar, validated form input, fixed input class bug
> After talking with team, we decided that clicking the graph should show a table below the graph rather than a modal. Josh and I will develop this further. Will be meeting client on 11.13.19 and will ask what

***

### 11.12.19
* Added on click functionality to graph
* Developed a table for displaying results
> Have now developed the results page to have the intended functionality of clicking on a point on the graph and opening the corresponding table below the chart. The data on the results page is random as of now. This means we will still need to implement AJAX requests for the back-end and develop the needed functionality to send the correct data back. Also will be meeting with the client on Wednesday 11.13.19 and will ask them to look over the front-end to see if anything needs changed or added to.

***

### 11.13.19
* Met with client
* Demo'd the front-end project
> Got feedback on the front-end of the project. Will need to add three more fields for the Portfolio Setup page. These are Maximum Number of Trades per Day, Minimum Trading Length, and Maximum Trading Length. The client also clarified which columns they want to see on the table for the results page.

*** 

### 11.17.19
* Met with team at library
* Made changes based on feedback
> Josh and I added the input fields to the portfolio setup page and also the new columns for the results table. We then merged the results page branch to master and pulled down these changes on the server so they are live. This week we should try getting AJAX request working. Also, some refactoring should be done on the front-end code (could separate the JavaScript from the markup).

***

### 11.21.19
* Refactored code to remove JavaScript from markup and put it into separate files

***

### 11.22.19
* Met with Josh and Tej at library
* Wrote pseudo-code for overall algorithm
* Decided on a data structure for result
> In meeting today we realized that adding the data to the tables the client provided wouldn't be necessary and would over-complicate the project. It will suffice to build a data structure that can hold all data relevant to the simulation that can be passed to the front end as JSON. 

***

### 12.1.19
* Met with team at library
* Setup phpunit testing files.
* Began writing unit test for getPriceHistory method. Will need to wait for final version of this method to finish writing test.
* Tom sent result data to front-end, so Josh and I refactored the random data for the results page to show the actual data.
> Will likely meet with client tomorrow to demo what we have. I have three blockers for completing the printing of the actual results. The stock symbol will need to be included in the result data structure along with the strike price. Also, the current price sometimes isn't present (null), so will need to discuss with team about getting consistent price data.

***

### 12.2.19
* Met with team in class
* Team met with client and then at library after
* In class, I helped Blake set up his environment to write PHPUnit tests
> When meeting with Don, we showed him the calculations we have performed and the CSV file. He checked our math and found some errors. Also, he pointed out some more columns that needed to be shown on the table that I will need to add in. 
> Focused on finishing getting Blake set up with writing unit tests. I started to add those columns mentioned above into the table, but ran out of time and will pick up here tomorrow. 
 
***

### 12.3.19
* Met with team at FPAT. 
> After waiting on Tom and Tej to make their back end changes, I was able to add the newly requested columns to the table. At the end of the meeting, we merged everything to the master branch and also did a pull on the staging server so that the changes were live. 

***

### 12.5.19
* Met with client. 
> Don noticed one small outstanding error that we will need to fix, but it was interesting when he gave us insight into how he was going to use the project. 

***

### 12.7.19
* Met with team at my apartment. 
> Worked on getting the last outstanding bug fixed. Tom will also be adding the functionality for the "put strategy."

***

### 12.8.19
* Met with team at library. 
> Put final presentation together. I built a new architecture image to look more professional. We merged the remaining changes to master and pulled those on the staging server. This project is complete. I will practice the presentation for tomorrow. 


