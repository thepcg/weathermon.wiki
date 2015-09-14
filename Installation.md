# Installing Weathermon

## Step 1 - Software Prerequisites

Weathermon is written in [Node.js](https://nodejs.org/en/). The latest version of Node.js should be installed prior to following these instructions. 

## Step 2 - Copy Weathermon to a folder

While you can manually download files from Github, I highly recommend downloading and installing Git to pull down the latest version of the code. Once you have Git installed you can do something like this to copy the 'weathermon' folder and all of the program's files:

In Linux / OSX / Windows Bash

`user@computer~ git clone https://github.com/thepcg/weathermon`

In Windows CMD or PowerShell

`C:\Users\User> cd "C:\Program Files (x86)"
C:\Program Files (x86)> git clone https://github.com/thepcg/weathermon`

## Step 3 - Use NPM (Node Package Manager) to download the program's dependencies

In Linux / OSX / Windows Bash

`user@computer:~$ cd weathermon`

`user@computer:~/weathermon$ npm install`

In Windows CMD or PowerShell

`C:\Users\User> cd "C:\Program Files (x86)\weathermon"`

`C:\Program Files (x86)\weathermon> npm install`

## Step 4 - Configure weathermon
Edit server.js: Change the outputFolder variable to match your desired output folder

`var outputPath = "C:\\Users\\Username\\Some Folder\\"`

Edit the template files in weathermon\templates or create your own

## Step 5 - Test weathermon

From a command line in the weathermon folder, run node and pass it the server.js file. Within a few moments the output files should appear in their destination. 

`>node server.js`

## Step 6 - Make a scheduled task

If you'd like to automate this process, make a scheduled task (Windows) / cron job (Linux) and you're on way!

