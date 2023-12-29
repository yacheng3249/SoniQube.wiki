### S3 (Simple Storage Service)
* You can store big files, small files, media content, source code, spreadsheets, etc(literally whatever you want) on S3.
* Useful in a variety of contexts:
  * Website Hosting - store content like static content for the website including html, css, javascript, etc.
  * Database Backups
  * Data Processing Pipelines
* Core concepts:
  * Buckets - the name needs to be globally unique.
* [S3 commands with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html)

### Route 53
* You can set your domain registration which points to that actual index.html and loads up the website when someone tries to go to your website.

### CloudFront
* It allows you to set up and deploy contributions that replicate some of the content from your general object storage to regional nodes, so you can have your application source deployed across the world close to the end users and optimize the experience for the users. For example, if you have customers that are located in Europe or Asia and they have to hit the North America server which takes some time, they will face some performance degradation without CloudFront.
* It allows to enable https.
* When you update the content in your S3 bucket and want those changes to be reflected immediately in CloudFront, you can use CloudFront's cache invalidation feature:
  * Open the CloudFront console.
  * Select your distribution.
  * Go to the "Invalidations(無效判定)" tab.
  * Choose "Create Invalidation."
  * Enter the paths you want to invalidate. For example, `/*` invalidates all files. Note that it may take some time for the invalidation to complete.

### AWS Lambda
* It is a serverless compute service which you can write and deploy functions.
* It offers the ability to run code, host apis, do event processing, etc without worrying about servers.
* We pay per execution. (only pay for how many times we run our code)
* Workflow: create a function -> write and upload your code -> deploy and run the function

### RDS（Relational Database Service)
* setting with MySQL:

### CloudFormation
* It allows you to create and define a file which includes all the aws things you want to create, and then upload that to Cloudformation. Cloudformation will take that file and deploy every single thing for you.
* Key Concepts:
  * Create templates containing resources

    ![截圖 2023-06-29 下午12 42 12](https://github.com/yacheng3249/SoniQube/assets/78929479/a54bb9ef-7372-4123-8621-fd20bd0556ca)

* CloudFormation + serverless
  ```
  aws configure
  ```
  * Client:
    ```
    npm run build
    serverless
    ```
  * Server:
    ```
    serverless deploy
    ```




