Add npm dependencies:

    npm install --save uuid @aws-cdk/aws-dynamodb
    npm install --save-dev @types/uuid webpack webpack-cli ts-loader

## 5.1 Lambda API code

Extract API code from [step5-pin-api.zip](files/step5-pin-api.zip) to `./`

    ./lib/api/pin-lambda.ts                     - Lambda handler code for Pin API
    ./lib/api/utils/s3.utils.ts                 - Helper functions for S3 operations
    ./lib/shared/                               - root of shared code between API and Angular
    ./lib/shared/types/nominatim.types.ts       - Types for Nominatim geocoder responses
    ./lib/shared/types/pin.types.ts             - Types used in Pin API
    ./lib/shared/utils/point.utils.ts           - Helper functions for LatLng points
    ./pin-request.json                          - example request body for: POST /pin

## 5.2 Setup API build with Webpack

Add webpack config file for API build: `./lib/webpack.api.js`

    const { path: rootPath } = require('app-root-path');
    const { resolve } = require('path');
 
    const awsModules = ['aws-sdk', 'aws-sdk/clients/dynamodb', 'aws-sdk/clients/s3'];
 
    const config = {
      mode: 'none',
      context: resolve(rootPath),
      entry: {
        'hello-lambda': './lib/api/hello-lambda.ts',
        'pin-lambda': './lib/api/pin-lambda.ts'
      },
      externals: [...awsModules],
      module: {
        rules: [
          {
            test: /\.ts$/,
            exclude: [/node_modules/],
            use: [{
              loader: 'ts-loader',
              options: { configFile: 'tsconfig.api.json' }
            }]
          }
        ]
      },
      resolve: { extensions: ['.ts', '.js'] },
      output: {
        filename: '[name].js',
        libraryTarget: 'commonjs2',
        path: resolve(rootPath, 'dist/api')
      },
      target: 'node',
      devtool: 'cheap-source-map'
    };
 
    module.exports = config;

Update `api:build` script in `./package.json`

    "api:build": "trash dist/api && webpack --config lib/webpack.api.js",

- Build API code: `npm run api:build`
- Check API production code in **`./dist/api`**

## 5.3 Define cloud resources for Pin API

TODO