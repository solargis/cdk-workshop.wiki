![](images/png/step-9.png)

Add npm dependencies:

    npm install --save @aws-cdk/aws-cloudfront

Define CloudFront cloud resource: `./cdk/cdk-workshop-stack.ts`

    import { CloudFrontWebDistribution, CloudFrontWebDistributionProps, PriceClass } from '@aws-cdk/aws-cloudfront'; 
 
    // ...
  
    const cloudFrontProps: CloudFrontWebDistributionProps = {
      priceClass: PriceClass.PRICE_CLASS_100,
      originConfigs: [{
        s3OriginSource: { s3BucketSource: webBucket },
        behaviors: [
          {
            pathPattern: 'index.html',
            defaultTtl: Duration.seconds(0),
            maxTtl: Duration.seconds(0),
            minTtl: Duration.seconds(0)
          },
          { isDefaultBehavior: true }
        ]
      }]
    };
 
    const cloudFront = new CloudFrontWebDistribution(this, 'WebDistribution', cloudFrontProps);
 
    new CfnOutput(this, 'WebDistributionDomainName', { value: cloudFront.domainName });

Deploy CloudFront into AWS (takes 10~30min)

    cdk deploy

- Navigate browser to URL returned as `WebDistibutionDomainName` output
- Check CloudFront distribution in [AWS Console](https://solargis-sandbox.signin.aws.amazon.com/console "userXY/userXYuserXY"): **Services > CloudFront**