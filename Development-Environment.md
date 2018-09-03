Here's what you need to develop on the imageland repo.

## Source Code
We have a git monorepo in github.  These are some things you'll need to do in order to checkout the source code and submit changes.

1. Obtain your imageland.us email address and use it to sign up for a github account (should should have gotten an email to confirm your personal email address). Have the admin user add you as a collaborator.  (while you're at it join the slack channel)
1. Install sourcetree on your machine.  This is a popular (free) visual git client from Atlassian.
1. Clone the repo by adding a new remote with this url and authenticate with your github credentials. `https://github.com/imagelandadmin/imageland.git`
1. Create a branch off of master and make some changes. Commit and push the branch with those changes to the remote. Create a pull request to merge your branch into master.

## IDE
For working on the front-end, I recommend installing visual studio code (not to be confused with visual studio).  This is a free general-purpose, light-weight text editor.  It has plugins for most things, and is particularly good for javascript, html, css, etc. Inside the app, add it to your PATH (google it for instructions).  Then you can open a terminal, change to the directory of the imageland repo.  In there run `code .` and it should open the project.  You'll also want to install the chrome extension to debug angular.  See: https://code.visualstudio.com/docs/nodejs/angular-tutorial

## Angular CLI
The angular CLI handles building and running the front end. You will need to install node.js on your machine. This comes with npm (node package manager).  Verify you have npm by running `npm -v` in your console.  Once that is done, use npm to install the angular CLI (command line interface) with the command `npm install -g @angular/cli`. Next, install the necessary modules by switching to the imageland folder and running `npm install`. The angular CLI handles building and running the front-end locally. If you run `ng serve -o` inside the project folder it will run the project and open a browser pointed at the running instance. While you keep this running it will watch the project files and automatically re-build when you make changes.

## Amplify CLI
The Amplify CLI has command line tools to interact with AWS.  It is a node module, but I'm not sure if you need the python aws cli as well.  If so, you'll need python 3 (you probably have python 2.7 on a mac which is a real pain in the ass).  Verify by running `python --version`.  If you need python3, install homebrew from the interwebs first and proceed with the commands below.
```
# note: try this first, you may not need the aws cli for using amplify... if it doesn't work, do the steps below to install the aws cli.
npm install -g @aws-amplify/cli
amplify configure

brew install python3
# the next three commands fix an error installing python3 on high sierra+
sudo chown -R $(whoami) $(brew --prefix)/*
sudo install -d -o $(whoami) -g admin /usr/local/Frameworks
brew link python3
echo 'export PATH="$(brew --prefix python)/libexec/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
python --version
brew postinstall python3
which pip3
curl "https://s3.amazonaws.com/aws-cli/awscli-bundle.zip" -o "awscli-bundle.zip"
unzip awscli-bundle.zip
sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
aws --version
aws configure
```
