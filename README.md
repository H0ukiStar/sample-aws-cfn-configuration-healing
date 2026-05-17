# CloudFormation Configuration Healing with Durable Functions

Automatic detection and healing of CloudFormation stack drift using AWS Lambda with Durable Functions.

This sample demonstrates how to automatically detect configuration drift in CloudFormation stacks and heal them by creating and executing change sets using the AWS Durable Execution SDK for Python.

## Features

- **Automatic Drift Detection**: Detects configuration drift in CloudFormation stacks
- **Automatic Healing**: Creates and executes change sets to restore the stack to its desired state
- **Durable Functions**: Uses AWS Lambda Durable Execution SDK to handle long-running operations reliably
- **SNS Notifications**: Sends notifications about drift detection and healing operations
- **Error Handling**: Comprehensive error handling for drift detection and change set operations

## Installation

Deploy using the AWS SAM CLI with the following commands:

```bash
cd configuration-healing
sam build
sam deploy --guided
```

During the guided deployment, you will be prompted to provide:
- **SNS Topic ARN**: The ARN of an SNS topic for notifications

## Usage

**Sample templates are available here**:
- [sample.yaml](https://github.com/H0ukiStar/sample-aws-cfn-configuration-healing/blob/main/sample/sample.yaml) - A sample CloudFormation stack that can be monitored and healed by this Durable Functions
- [sample-execution-role.yaml](https://github.com/H0ukiStar/sample-aws-cfn-configuration-healing/blob/main/sample/sample-execution-role.yaml) - Creates the IAM execution role required to deploy the sample stack

### Deploying the Sample Stack

1. First, create the execution role:
   ```bash
   cd sample
   aws cloudformation deploy --template-file sample-execution-role.yaml --stack-name sample-execution-role --capabilities CAPABILITY_IAM
   ```

2. Deploy the sample stack using the created role:
   ```bash
   aws cloudformation deploy --template-file sample.yaml --stack-name your-sample-stack --role-arn <execution-role-arn>
   ```

3. Configure the drift healing function to monitor this stack

### For more details, see these articles
- **Qiita (日本語)**: [Durable Functions を用いて CloudFormation のドリフトを自動修復する](https://qiita.com/h0uk1st4r/items/2e6b02077baf64581f50)
- **dev.to (English)**: [Automatically Healing CloudFormation Drift with Durable Functions](https://dev.to/aws-builders/automatically-healing-cloudformation-drift-with-durable-functions-bhm)

## Notes

* Author: H0ukiStar ([X](https://x.com/H0ukiStar) | [GitHub](https://github.com/H0ukiStar))
* License: [MIT](https://github.com/H0ukiStar/sample-aws-cfn-configuration-healing/blob/main/LICENSE.md)
* Repository: [sample-aws-cfn-configuration-healing](https://github.com/H0ukiStar/sample-aws-cfn-configuration-healing)
