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
- [Node.js](https://nodejs.org/en/)
- [TypeScript](https://www.typescriptlang.org/)
- [AWS SDK](https://aws.amazon.com/sdk-for-node-js/)
- [Angular](https://angular.io/)

## Prerequisites
- [nodejs v10](https://nodejs.org/)
- [Git client](https://git-scm.com/downloads)
- IDE ([WebStorm](https://www.jetbrains.com/webstorm/download), [Visual Studio Code](https://code.visualstudio.com/), ...)
- Java JRE 1.8+ (optional, for step-8 - local environment)

## Environment setup
### Install AWS CDK
`npm install -g aws-cdk`

Verify install: `cdk --version` should return something like `1.13.1 (build 96cfc63)`

### Setup AWS credentials
Save provided AWS credentials to file (homedir): `~/.aws/credentials`

    [default]
    aws_access_key_id = XXXXXXXXXXXXXXXXXXXX
    aws_secret_access_key = YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY
    region = eu-central-1

> To use **AWS profile** - prefix all cdk commands with `AWS_PROFILE=[myprofile]`
> e.g. `AWS_PROFILE=sandbox cdk ls`<br>
> `--profile [myprofile]` option will not work in this workshop setup

> To use **own AWS account** - launch `cdk bootstrap` command first, to initialize CDK resources in the AWS.
> It takes few minutes to complete. This is already done in the provided account. 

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