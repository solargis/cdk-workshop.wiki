## Checkout project repository
Checkout project repository with empty CDK project:

    git clone https://github.com/solargis/cdk-workshop.git
    cd cdk-workshop

Install npm dependencies:

    npm install

> Alternatively, download and extract [cdk-workshop-repo.zip](files/cdk-workshop-repo.zip) archive

Initial repository content:

    ./cdk/cdk-workshop.ts       - CDK entry point, defines CDK application and stacks
    ./cdk/cdk-workshop-stack.ts - CDK stack definition, we will define cloud infrastructure here
    ./cdk.json                  - basic CDK configuration, link to CDK entry point
    ./package.json              - node package config, we will add dependencies and scripts here
    ./tsconfig.json             - TypeScript configuration for CDK code

> Initial repository was created with following steps:
> - `mkdir cdk-workshop`<br>`cd cdk-workshop`
> - `cdk init app --language=typescript`
> - moved CDK code from `./bin` and `./lib` to `./cdk`
> - standardized ES6 imports
> - removed tests and not relevant code

Run CDK commands:
- **`cdk ls`** - list stacks in current CDK application
- **`cdk synth`** - synthetize CloudFormation stack template
- **`cdk diff`** - show changes between deployed CloudFormation stack and current stack in CDK code
> `cdk diff` Shows unauthorized error, this is OK for now.

## Add user to stack name

Add npm dependency:

    npm install --save aws-sdk

Update stack name in `./cdk/cdk-workshop.ts`

    import * as IAM from 'aws-sdk/clients/iam';

    new IAM().getUser((err, res) => {
      const app = new App();
      new CdkWorkshopStack(app, `cdk-workshop-${res.User.UserName}`);
    });

Run **`cdk ls`** again to check if stack name is correct: `cdk-workshop-userXY`

## Deploy initial stack into AWS

    cdk deploy

- Navigate to AWS Console: https://solargis-sandbox.signin.aws.amazon.com/console
- Sign in with username `userXY` and password `userXYuserXY`
- Ensure region is switched to **EU (Frankfurt)**
  > region switch is located in the header on the right side
- Navigate to **Services > CloudFormation** and check stack creation status

### Proceed to [[Step 1: Simple web|Step-1:-Simple-web]]

***

## Cleanup after completing workshop

Destroy CloudFormation stack created by CDK:

    cdk destroy

> S3 buckets are not deleted on CloudFormation stack delete, we need to delete S3 buckets manually

Delete S3 buckets (requires [AWS CLI](https://aws.amazon.com/cli/)):

    aws s3 ls   (to find buckets: imagebucket and webbucket)
    aws s3 rb --force s3://cdk-workshop-userXY-imagebucketXXXXXXXX-XXXXXXXXXXXX
    aws s3 rb --force s3://cdk-workshop-userXY-webbucketYYYYYYYY-YYYYYYYYYYYY

Or delete S3 buckets manually in [AWS Console](https://solargis-sandbox.signin.aws.amazon.com/console): **Services > S3**