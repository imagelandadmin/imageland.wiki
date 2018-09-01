Here's what you need to develop on the imageland repo.

## Source Code
We have a git monorepo in github.  These are some things you'll need to do in order to checkout the source code and submit changes.

1. Obtain your imageland.us email address and use it to sign up for a github account (should should have gotten an email to confirm your personal email address). Have the admin user add you as a collaborator.  (while you're at it join the slack channel)
1. Install sourcetree on your machine.  This is a popular (free) visual git client from Atlassian.
1. Clone the repo by adding a new remote with this url and authenticate with your github credentials. `https://github.com/imagelandadmin/imageland.git`
1. Create a branch off of master and make some changes. Commit and push the branch with those changes to the remote. Create a pull request to merge your branch into master.

## IDE
For working on the front-end, I recommend installing visual studio code (not to be confused with visual studio).  This is a free general-purpose, light-weight text editor.  It has plugins for most things, and is particularly good for javascript, html, css, etc. Inside the app, add it to your PATH (google it for instructions).  Then you can open a terminal, change to the directory of the imageland repo.  In there run `vscode .` and it should open the project.

For working on the kotlin services, download and install IntelliJ Community Edition.  This should come packaged with most of what you need here (Java, Kotlin, and Gradle). Gradle handles building the project and pulling down dependencies.  Now you can build the "fat jar" in IntelliJ by opening the project and running the shadowJar task from the gradle window.  You should now have a lambda-dev-all.jar artifact under builds/libs.  

## Angular CLI
The angular CLI handles building and running the front end. You will need to install node.js on your machine. This comes with npm (node package manager).  NPM is similar to gradle, but for javascript.  Verify you have npm by running `npm -v` in your console.  Once that is done, use npm to install the angular CLI (command line interface) with the command `npm install -g @angular/cli`. Next, install the necessary modules by switching to the UI folder and running `npm install`. The angular CLI handles building and running the front-end locally. If you run `ng serve -o` inside the UI project it will run the project and open a browser pointed at the running instance. While you keep this running it will watch the project files and automatically re-build when you make changes.

## AWS CLI
The AWS CLI had command line tools to interact with AWS.  Everyone should install this.  You'll need python 3 (you probably have python 2.7 on a mac which is a real pain in the ass).  Verify by running `python --version`.  If you need python3, install homebrew from the interwebs first and proceed with the commands below. We'll also be installing sam local here.
```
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
pip3 install aws-sam-cli
sam --version
```

## Serverless
The backend services run in AWS using the serverless framework.  This framework can also run the services locally in a way that mimics how they run on AWS. To run the serverless infrastructure locally, first install docker and verify by running `docker version` in a console. Probably should download postman as well.  Next run the commands below from within the imageland/lambda folder.  It'll probably take awhile the first time as it downloads the docker image and may timeout. But, it should succeed on subsequent invocations.

```
npm install -g serverless
npm install --save-dev serverless-sam
```
Now you should be able to launch and execute the lambda functions with the following:
```
sls sam export -o template.yml

# one-off request from cmd line
sam local invoke Graphql <<< "{query:'{welcome}'}"

# launch endpoint and hit from browser, postman, or curl
sam local start-api
curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://127.0.0.1:3000/graphql
```


