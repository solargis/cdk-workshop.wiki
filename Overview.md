## CDK Fullstack Workshop

This workshop will guide you step by step to create a fullstack javascript map application in the AWS cloud. 

Cloud resources and deployment into the cloud will be fully managed by **infrastructure as code**: [AWS Cloud Development Kit](https://docs.aws.amazon.com/cdk/latest/guide/home.html)

Online application [DEMO](https://cdk-workshop.solargis.com)

## Solution
![](images/svg/solution.svg)

**Cloud resources used**
- [AWS S3 buckets](https://aws.amazon.com/s3/) - File storage
- [AWS DynamoDB table](https://aws.amazon.com/dynamodb/) - Document database
- [AWS Lambda functions](https://aws.amazon.com/lambda/) - Backend code
- [AWS Lambda layer](https://docs.aws.amazon.com/lambda/latest/dg/configuration-layers.html) - Binary dependencies
- [AWS API Gateway](https://aws.amazon.com/api-gateway/) - API integration
- [AWS CloudFront](https://aws.amazon.com/cloudfront/) - Global content delivery network (CDN)
- [AWS CloudFormation](https://aws.amazon.com/cloudformation/) - Management of cloud infrastructure

**Technologies used**
- [Node.js](https://nodejs.org/en/) - JavaScript runtime for backend and CDK
- [TypeScript](https://www.typescriptlang.org/) - Typed superset of JavaScript
- [AWS CDK](https://docs.aws.amazon.com/cdk/latest/guide/home.html) - Cloud development kit
- [AWS SDK](https://aws.amazon.com/sdk-for-node-js/) - AWS software tools
- [Angular](https://angular.io/) - Web framework
- [Leaflet](https://leafletjs.com/) - Interactive maps
- [sharp](https://sharp.pixelplumbing.com/en/stable/) - Image manipulation library
- [webpack](https://webpack.js.org/) - code builder
- [serverless](https://serverless.com/) - used for local testing only

## Workshop steps

- [[Project setup|Project-setup]]
- [[Step 1: Simple web|Step-1:-Simple-web]]
- [[Step 2: Simple API|Step-2:-Simple-API]]
- [[Step 3: Integrate Simple API into Simple web|Step-3:-Integrate-Simple-API-into-Simple-web]]
- [[Step 4: Simple Angular app|Step-4:-Simple-Angular-app]]
- [[Step 5: Pin API|Step-5:-Pin-API]]
- [[Step 6: Pin Angular app|Step-6:-Pin-Angular-app]]
- [[Step 7: Pin Thumbnails|Step-7:-Pin-Thumbnails]]
- [[Step 8: Local development environment|Step-8:-Local-development-environment]]
- [[Step 9: CloudFront CDN|Step-9:-CloudFront-CDN]]
- [[Step X: Cleanup|Step-X:-Cleanup]]