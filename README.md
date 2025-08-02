🚀 Project Overview
This project demonstrates how to build a scalable, distributed backend API on AWS—with zero server management.
It uses:

AWS Lambda for your application logic

API Gateway to provide REST endpoints

DynamoDB for scalable, cloud-based NoSQL storage

🏁 Prerequisites
An AWS account (Free Tier is fine)

Credit or debit card (required for AWS sign-up)

Basic familiarity with any programming language (code is provided)

Postman installed (for testing APIs)

1. Setup DynamoDB Table
Log into your AWS Console and open the DynamoDB service.

Click “Create table”.

Table name: tasks

Partition key: id (String)

Click “Create table”.
(Leave other settings at default for beginners.)

2. Create a Lambda Function
Go to AWS Lambda in the console.

Click “Create function” > “Author from scratch”.

Name: taskCrudHandler

Click “Create function”.

Attach permissions:
4. In your Lambda function, select the “Configuration” tab > “Permissions”.
5. Click the IAM Role name shown.
6. Add these AWS managed policies:

3. Add Lambda Function Code
On the “Code” tab for your Lambda function, paste in the project’s CRUD API code.

Click “Deploy”.

4. Create the API Gateway REST API
Open the API Gateway service.

Click “Create API” > “REST API” > “Build”.

API name: taskAPI

In the left menu, click “Resources”, then “Create Resource”.

Resource Path: /task

Select the new /task resource, click “Create Method”, and choose “POST”, “GET”, “PATCH”, and “DELETE”—one by one.

For each method:

Integration type: Lambda Function

Lambda Function: taskCrudHandler

5. Deploy Your API
Click “Actions” > “Deploy API”.

Deployment stage: production (create if needed).

After deployment, copy the Invoke URL—this is your live API endpoint.

6. Test the API with Postman
Open Postman.

Use your Invoke URL, e.g. https://xyz.amazonaws.com/production/task

GET: Retrieve all tasks.

POST: Add a new task ({ "id": "1", "description": "Learn AWS" })

PATCH: Update a task’s description.

DELETE: Remove a task by id.

Check DynamoDB table to verify CRUD operations.

7. Monitor & Debug with CloudWatch
Open CloudWatch Logs in AWS to see logs from your Lambda executions.

Inspect logs for errors or successful operations.


