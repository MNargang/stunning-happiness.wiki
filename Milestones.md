Project steps
Project phases:

Pre:

Establish Project Milestones

Configure git, figure out how to use it well enough to
	Create
	Copy
	Upload
	Download
	Delete
	
Deliver: a git repository for your project

Configure and Deploy a ruby on rails node to EC2 with Chef

Make sure you can check all your code in and out of git without keys.
Make sure you can upload and download your EC2 cookbook to chef
Make sure you can upload and download your ruby and rails cookbook to chef
Make sure you can bootstrap them both to an ec2 node
Make sure you can tear down a node

Deliver one ruby on rails chef node
		one cookbook

Create a basic ruby on rails app with chef
Deliver: 	One hello world webserver
			One cookbook

Create one ruby on rails app that communicates with a manually created tropo app
Deliver:  	One ruby on rails node that talks to IVR
			One cookbook
Create one tropo app programmatically 
Create the app
Collect the phone number
Point it at webserver
test it
programmatically delete the app

Deliver:	One script

Main app planning
Pseudocode app to answer phone, authenticate user, and announce the number of running nodes and answer alivechecks
Pseudocode method to register against google app engine
Pseudocode method to answer alive checks on google app engine
Pseudocode prototype webapp to simulate authentication (Only one canned ID and PIN number)
Pseudocode test cases for main app, registration, and alivechecks
Pseudocode test cases for auth
Write main app tests cases
Write auth test cases
Write main app
Write auth simulator method

Deliver:  One working ruby on rails app 

Write google 

https://cloud.google.com/appengine/docs/go/config/cron#creating_a_cron_job
