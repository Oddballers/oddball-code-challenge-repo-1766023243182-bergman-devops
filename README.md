# oddball-code-challenge-repo-1766023243182-bergman-devops

# Coding Challenge

## Problem Description
Josh, as part of your application for the DevOps position, you will be tasked with creating and improving a CI/CD pipeline using AWS services. This challenge is designed to test your skills at an intermediate level, focusing on your understanding of infrastructure as code, CI/CD best practices, and container management.

## Requirements
- Create an AWS Lambda function using Terraform.
- Set up a CI/CD pipeline using GitHub Actions that deploys the Lambda function.
- Ensure the pipeline includes steps for testing and deployment.
- Document the process and provide comments in your code.

## Technical Specifications  
- Use AWS services such as Lambda and S3.
- Utilize Terraform for infrastructure as code.
- Implement GitHub Actions for CI/CD.
- The solution should be completed in 90 minutes.

## Starter Files

### File 1: `lambda_function.py`
```python
import json

def lambda_handler(event, context):
    # This function returns a greeting message
    name = event.get('name', 'World')
    message = f"Hello, {name}!"
    return {
        'statusCode': 200,
        'body': json.dumps(message)
    }
```

### File 2: `terraform/main.tf`  
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_lambda_function" "greeting_function" {
  function_name = "greeting_function"
  runtime       = "python3.8"
  role          = aws_iam_role.lambda_exec.arn
  handler       = "lambda_function.lambda_handler"
  
  s3_bucket = "my_bucket"
  s3_key    = "lambda_function.zip"

  environment {
    name = "HelloWorld"
  }
}

resource "aws_iam_role" "lambda_exec" {
  name = "lambda_exec_role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
      Effect = "Allow"
      Sid    = ""
    }]
  })
}
```

### File 3: `.github/workflows/deploy.yml` (if applicable)
```yaml
name: Deploy Lambda Function

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v1
        with:
          terraform_version: 1.0.0

      - name: Terraform Init
        run: terraform init

      - name: Terraform Apply
        run: terraform apply -auto-approve
```

## Sample Data (if applicable)
No sample data is required for this challenge.

## Evaluation Criteria
- Correctness and functionality of the Lambda function.
- Proper setup and configuration of Terraform and AWS resources.
- Clarity and readability of the documentation and code.
- The effectiveness of the CI/CD pipeline.

## Submission Instructions
Please submit your solution as a ZIP file containing the three starter files above. Ensure that your code is properly formatted and that all required dependencies are included.