Destroy CloudFormation stack created by CDK:

    cdk destroy

> S3 buckets are not deleted on CloudFormation stack delete, we need to delete S3 buckets manually

Delete S3 buckets (requires [AWS CLI](https://aws.amazon.com/cli/)):

    aws s3 ls   (to find buckets: imagebucket and webbucket)
    aws s3 rb --force s3://cdk-workshop-userXY-imagebucketXXXXXXXX-XXXXXXXXXXXX
    aws s3 rb --force s3://cdk-workshop-userXY-webbucketYYYYYYYY-YYYYYYYYYYYY

Or delete S3 buckets manually in [AWS Console](https://solargis-sandbox.signin.aws.amazon.com/console): **Services > S3**