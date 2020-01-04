# My Thoughts On Designing Serverless Software

### Local Development is Super Important & So is Version Control
- Trade off between SAM/Serverless, CDK/Terraform, 

### Have Organization Specific Lambda Layers Instead Of

### Build a Function Warmer to Optimize API Response Time

### Choose Monolithic Vs Single Purpose Api Functions
- Share code scripts easily
- Functions more likely to be kept warm

### Avoid Use of Services Services You cannot mock
- Example Cognito

### DO NOT try to Mock services from scratch

### USE Infrastructure as Code 

### Separate Your Application into Stacks Based On Risk and Privileges
This can be true of any Cloud application. 

### Wish Current Tooling Performed Better (Speed)

### API's Can Be Super Light

### While It Scales Automatically Has Ops Challenges of It's Own
- SAM Templates 
- Iam Permissions
- Function Warming