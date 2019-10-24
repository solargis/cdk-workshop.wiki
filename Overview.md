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

Start with the [[Project setup|Project-setup]] and follow with workshop steps. 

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

Some steps contains provided source code as zip archive. Extract the zip into the root project directory.
> Default behavior in Windows is that existing files are not replaced when extracting archive, so better will be to extract the zip into different folder and move files to project directory.

### Working with Git branches

Only [[Project setup|Project-setup]] is required one-time step. 

All other steps can be fast-forwarded by checking out Git branch, e.g:

    git checkout step-3/webindex
    npm install

And follow step instructions.

> NOTE: if you have uncommited work in project repository it is not possible to checkout new Git branch, you have 3 options:
> - `git stash` - move all local changes into a 'drawer', more info [here](https://git-scm.com/book/en/v1/Git-Tools-Stashing)
> - `git commit -a -m "my change"` - commit all changes to local branch
> - `git reset --hard HEAD` - remove all local changes

### Contacts

Feel free to contact us with any questions or difficulties with workshop or used technologies:

michal.moravcik<img src="images/svg/at.svg" width=15 style="color:blue">solargis.com

milan.skuhra<img src="images/svg/at.svg" width=15 style="color:blue">solargis.com

tomas.trungel<img src="images/svg/at.svg" width=15 style="color:blue">solargis.com

branislav.cief<img src="images/svg/at.svg" width=15 style="color:blue">solargis.com

### Next [[Project setup|Project-setup]]