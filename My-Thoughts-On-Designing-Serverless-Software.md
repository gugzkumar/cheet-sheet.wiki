### Local Development is Super Important & So is Version Control
Use AWS console to play and try different things out about not to develop or deploy your app. Use SAM/Serverless for Code development, CDK/Cloudformation/Terraform for handling Infrastructructure and networking.

### Avoid Use of Services Services You cannot mock
AWS offers many services that may seem appealing, but I would avoid them unless you have a way using them locally on your computer. For example I avoid using Cognito Authorizers because there is not a reliable way to test them in sam. Instead I build authentication logic into the Lambda Function, because I can test that. I also do not use step functions because of this.

### DO NOT try to Mock services from scratch
Trying to mock a Cloud service is a Herculean task. There is no way you will be able to implement the nuances and keep up with it in a timely manner. Rely on libraries, or tools that are open source and well maintained. If there are services like S3, which you're lambda can invoke, you don't need to even mock it. Just provision them specifically for local development. They are cheap and quick to make and this is much more reliable.

### Have Organization Specific Lambda Layers Instead Of App specific
If you have several different App's running on serverless architecture, don't build specific layers. Have another repo/platform create universal layers for your organization. Then you can share the layers among all your apps.

### Build a Function Warmer to Optimize API Response Time
Lambda needs to provision

### Choose Monolithic Vs Single Purpose Api Functions
While Monolithic functions may feel like the wrong direction, its a lot easier - Share code scripts easily
- Functions more likely to be kept warm

### USE Infrastructure as Code 
Serverless relies on bevy of different resources. Use IaC to make your life easier.

### Separate Your Application into Stacks Based On Risk and Privileges
This can be true of any Cloud application. Not every organization is going to give everyone permissions. Also the Risk profile for different s

### Wish Current Tooling Performed Better (Speed)
SAM is quite slow when it comes evaluating requests because of how long it takes to run Docker. 

### API's Can Be Super Light
No need for a Router, Controller, Dependency injection. Everything is an isolated script.

### While It Scales Automatically Has Ops Challenges of It's Own
- SAM Templates (Developer now has to worry about it)
- Iam Permissions ()
- Function Warming ()

### Cloud Watch Logs Takes some Getting used to
