The page covers the setup of the environment in AWS.

## Configure AWS CLI
Assuming you have the aws cli installed (if not see development environment page), run `aws configure` and use the credentials for the cli IAM user in passpack.

## Deploy the UI
We host the UI as a static site in the website.imageland.us S3 bucket.  Deploying a new build is as simple as uploading it to S3.  Create a build by running the following command in the UI folder:
```
ng build --prod --aot
```
This should create a dist folder that has the minified build. Now this command can be used to upload the build to our s3 bucket.
```
aws s3 cp ./dist/ui s3://dev.imageland.us --recursive --acl public-read
```
There is an s3-deploy.sh script in the root of the UI folder that runs this command.  After upload your changes should be visible at https://dev.imageland.us.  If cloudfront is caching shit, you can hit the s3 bucket directly at http://dev.imageland.us.s3-website-us-east-1.amazonaws.com.