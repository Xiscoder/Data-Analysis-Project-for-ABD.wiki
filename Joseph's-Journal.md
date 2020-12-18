### 9/2/20 (0.75hrs)

Emailing back and forth with client

Setting up meeting for team and ABD

Team communication

### 9/4/20 (1 hr)

Installed and learning zenhub

### 9/4/20 (3 hr)

Back and forth communication with ABD team on meeting times etc

Meeting with ABD team to kick off project.

### 9/14/20 (3 hr)

Working on prospectus and making design decisions for application

Doing research on appropriate tooling to use and how to deploy REACT/Flask app

### 9/19/20 (4 hr)

Feasibility study and prototype creation. More technical discussion with team preparation for meeting with ABD

Slideshow work and prototype wiring up and repo management

### 9/23/20 (4 hr)

Communication with client back and forth.

Communication with team.

Technical planning for login and deployment

### 9/23/20 (8 hr)

Setting up environment and debugging issues for team mates

### 9/23/20 (3 hr)

Sprint report and more technical discussion

### 10/7/20 (3 hr)

Emails with clients and technical discussions with team. Technical dive into Material

### 10/10/20 (3 hr)

Design website and more discussion with team about data flow and interaction between entities. 

### 10/16/20 and 10/17/20 (6 hr)

Website design finished for homepage and full plan of User usage of homepage and application built. Built out the front end in terms of UI and integrated Material UI into project. Slacking and calling with team mates and more technical discussion about data modelling and how we are going to be doing the Data science part

### 10/19/20 (3 hr)

Git commits for sprint 2. Zenhub management and and future sprint planning for sprint 3. Presentation building and call with team mate about design changes. Journaling and evals.

### 10/23/20 (4 hr)

Research into material UIs selects, autocompletes and virtualization. Working through material UI selects and building out body of home page.

### 10/24/20 (3 hr)

Discussion with team about progress and general heading of project. Continuing on working through Material UI documentation and building out more of homepage.

### 10/28/20 (3 hr)

Virtualization research and attempt for existing users. Constructing excel files to be used for testing.

### 11/7/20 (1 hr)

Meeting with team to discuss progress. 

### 11/13/20 (5 hr)

Playing some catch up with team and project in terms of progress and heading. Fixing bugs with Material UI selects and working on new user layout. More virtualization progress but still hitting roadblocks here.

### 11/14/20 (8.5 hr)

Huge chunk of work done on page. Started and finished uploading using library SheetJs with Xlsx and ran into many bugs with this. Tried many other libraries before and had no success. Installed and ran SheetJS and fixed bug so that I can now upload and convert all types of Excel to JSON. Worked on making this process fast as we work with big files. Worked on reading in the excel so that there are no bugs even if fields are missing in the sheet.

### 11/16/20 (2 hr)

Worked on slides with team and discussed bugs and issues we are facing. Updated team on progress as well as personal situation. Spoke with team about future meetings with client and worked on plans for sprint 5 and 6.

### 11/16/20 (10 hr)

Another massive chunk of time in catch up as I finished everything on the main page functionality-wise. New and existing users now both work perfectly with suggestions and fields working with autocomplete. Gave up on virtualization as too many roadblocks for little reward. Added filter options to autocomplete for speed buff and size limitation. Wired up calculate to back-end and create POST requests for important data to be sent there. Cleaned up page and rewrote main data structure for existing users so that we can search correctly through it. Created more state hooks and worked them into the page so that user can flip between new and existing user and maintain state.

### 11/16/20 (4 hr)

Worked on slides. Communication with team. Finalizing excel prototype for testing of current website. Created response objects for requests to back-end. Bug fixes. Git Issues. Worked on catching up on journal. Created demo for presentation. Tickets for sprint 5. 

### 11/18/20 (3 hr)

Login/Deployment research. Looked at options with ADB2C and also other azure options as well as locally run sql dbs. Setup meeting with ABD's tech guy to discuss options.

### 11/19/20 (3 hr)

More research into login options and preparation for meeting with ABD. Communication with Brendan. Communication with team. Meeting with ABD's tech guy to discuss options and made formal plan. Zenhub issue altering.

### 11/20/20 (9 hr)
Long session trying to crack problem of super long loading of excel file. Solutions attempted: SheetJS, webworkers, multi-threading and loading screen. So many roadblocks here. Tried using browserify and webpack to move modules client side but couldn't get this to work

### 11/25/20 (10 hr)

Long session of breaking the back of uploading huge files and and making changes from what new data files are being recorded. Managed to get upload to work using Axios to pass filse straight to backend and then performing JSON operations there. Set up the necessary endpoints for this as well. Had call with coworker to discuss best practices when working with large files. Set up on backend file readers that read the sheets and create JSON objects. Set up handshake with front/backend to propagate the existing item fields as the sheets are now passed directly to backend. Many roadblocks here and any different solutions attempted


### 11/30/20 (9 hr)

Login page created. Login working with passing values waiting for backend to communicate with DB. Created Login Endpoint with pseudo checking for verification. Updated all HTTP requests to axios and created form-data so that files are sent quickly. Created way of saving uploaded file to backend server. Updated upload so that new and existing files now work with updated excel files and pass correct values to backend. Updated virtual environment to store correct Python packages. 

### 12/1/20 (2 hr)

Sprint report with team and journals. Discussion over current project situation and planning out last part of project

### 12/2/20 (3 hr)

Meeting with Joe Gass from ABD to discuss Deployment and work on setting up Apache server. Worked on apache server definition and built out code for setting up URL

### 12/2/20 (8 hr)

Deployment work. Managed to create production build for react app and to deploy that to apache server through 443 port with SSL encryption for https. Many roadblocks here.

### 12/11/20 (10 hr)

Deployment work. Got API running locally on the Server and then worked on getting ryp2 to work. Many roadblocks here with R version not installing correctly and various libraries having to be hunted down. Meeting with team and working on Rpy2 libraries. Had to reinstall apache and various libraries. 

### 11/12/20 (8 hr)

Deployment work. Finished getting R libraries to work. Started working on fully deploying API and hooking up to backend. Ran into issues here with virtual host not setting up correctly. Also ran into CORS issues with getting API setup and talking to frontend. Finished api deployment and ran into more python packages problems. 

### 12/14/20 (5 hr)

Finished deploying front end and backend. Fixed CORS so API only accepts requests from the front end. Got files passing between my machine to front end to backend working. got files storing on server correctly. Setup logout functionality. Created axios post blob request so that we can receive files back to front end and that they are automatically downloaded. Ran into corrupted file issues here so had to update axios post request to work with blobs

### 12/16/20 (6 hr)

Working on more deployment work. Trying to get server to be restarted. Installing new libraries that are needed on the server. Working with bugs relating to global environments. Presenting work to clients

### 12/17/20 (9 hr)

Bug fixing and recording demo. Issues with frontend download. Issue with debugging R. Issue with writing to server and to xlsx

## Total(167.5 hrs)







