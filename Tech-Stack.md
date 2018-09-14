## Tech Stack Front End
1. Angular 6 front end framework with SASS
1. Material UI components
1. AWS amplify javascript library for easy aws integration

## Tech Stack Back End
1. AWS CloudFormation infrastructure as code (managed by amplify)
1. AWS CloudFront content delivery over https
1. AWS S3 to host static website content
1. AWS Cognito user authentication w/ JWT (oauth with google/facebook)
1. AWS Cognito federated identities w/ IAM policies for object ACLs around dynamodb tables
1. AWS AppSync for GraphQL API endpoint
1. AWS Lambda function to run OCR through Google vision
1. AWS comprehend to classify documents and provide semantic search
1. AWS S3 object storage (images, ocr output, linked within dynamodb table)
1. AWS Elastic Search (indexed document searching)
1. Kibana dashboard for building reports based on data in elastic search (could be used for billing as well)
1. AWS DynamoDB for persistence


