![](images/png/step-2.png)

Add npm dependencies:

    npm install --save @aws-cdk/aws-apigateway @aws-cdk/aws-lambda aws-lambda
    npm install --save-dev @types/aws-lambda

Add Lambda handler code: `./lib/api/hello-lambda.ts`

    import { APIGatewayProxyEvent, Context, Callback } from 'aws-lambda';
 
    export function handler(event: APIGatewayProxyEvent, context: Context, callback: Callback) {
      console.log('*** hello ***', event);
      callback(null, {
        statusCode: 200,
        body: JSON.stringify({ message: `Hello from CDK Lambda, ${Date.now()}` })
      });
    }

Add TypeScript config for API code: `./lib/tsconfig.api.json`

    {
      "extends": "../tsconfig.json",
      "compilerOptions": {
        "outDir": "../dist/api",
        "declaration": false
      },
      "include": ["api"],
      "exclude": ["node_modules/**", "web*"]
    }

Add build script for API: `./package.json`

    "scripts": {
      "api:build": "tsc -p lib/tsconfig.api.json"
    }

Build API code:

    npm run api:build

- Check the compiled code in `./dist/api`

Pass user name from CDK app to stack: 

`./cdk/cdk-workshop.ts`

    // ...imports omitted

    new IAM().getUser((err, res) => {
      const userName = res.User.UserName;
      const app = new App();
      new CdkWorkshopStack(app, `cdk-workshop-${userName}`, { userName });
    });

`./cdk/cdk-workshop-stack.ts`
 
    export interface CdkWorkshopStackProps extends StackProps {
      userName: string;
    }
 
    export class CdkWorkshopStack extends Stack {
      constructor(scope: Construct, id: string, props: CdkWorkshopStackProps) {
        // ...

Define cloud resources for API: `./cdk/cdk-workshop-stack.ts`

    import { LambdaIntegration, RestApi } from '@aws-cdk/aws-apigateway';
    import { Code, Function, Runtime } from '@aws-cdk/aws-lambda';
    // ...
    
    // reference to compiled API code
    const apiCode = Code.fromAsset('dist/api');
   
    // Lambda handler definition
    const helloHandler = new Function(this, 'HelloHandler', {
      code: apiCode,
      runtime: Runtime.NODEJS_10_X,
      handler: 'hello-lambda.handler',
    });
 
    // API Gateway
    const api = new RestApi(this, `CdkWorkshopAPI_${props.userName}`);
 
    // API resource on /hello path
    const helloApi = api.root.addResource('hello');
    // GET /hello
    helloApi.addMethod('GET', new LambdaIntegration(helloHandler));
 
Check stack changes:

    cdk diff

Deploy simple API:

    cdk deploy

- Inspect Lambda in [AWS Console](https://solargis-sandbox.signin.aws.amazon.com/console "userXY/userXYuserXY"): **Services > Lambda**
- Go to **Monitoring > View logs in CloudWatch** to inspect logs from lambda handler
- Create test event: Select a test event > Configure test events > Select template "Amazon API Gateway AWS Proxy"
- Run Lambda test in AWS Console

#### Proceed to [[Step 3: Integrate Simple API into Simple web|Step-3:-Integrate-Simple-API-into-Simple-web]]