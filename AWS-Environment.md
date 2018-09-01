The page covers the setup of the environment in AWS.

## Configure AWS CLI
Assuming you have the aws cli installed (if not see development environment page), run `aws configure` and use the credentials for the cli IAM user in passpack.

## Deploy the UI
We host the UI as a static site in the website.imageland.us S3 bucket.  Deploying a new build is as simple as uploading it to S3.  Create a build by running the following command in the UI folder:
```
ng build --prod --aot
```
This should create a dist folder that has the minified build. 