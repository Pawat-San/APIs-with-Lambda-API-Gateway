<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# APIs with Lambda + API Gateway

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-api)

**Author:** Pawat Aphirujvasu  
**Email:** p.aphirugvasu@gmail.com

---

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-api_c9d0e1f2)

---

## Introducing Today's Project!

In this project, I will demonstrate how to setup an API using AWS Lambda and Amazon API Gatway. I'm doing this project to learn how APIs work and also setup a logic tier in our three-tier architechture.

### Tools and concepts

Services I used were Amazon Gataway and AWS Lambda.
Key concepts I learnt include Lambda functions, API resources and methods, Lambda proxy integration, writing API documentation, API stages invoke URLs for an API.

### Project reflection

This project took me approximately 2.5 hours, including demo and secret mission time. The most challenging part was understanding and writing the Lambda function code. It was most rewarding to create the resources and methods - super informative!

I chose to do this project today because how to set up logic tier of a web app i.e. the backend of the brains of my web app. This project defintely met my goals, and I leant lots about how an API works along the way.


---

## Lambda functions

AWS Lambda is a servvice that lets to run code without haveing to mangage any servers ourselves. That's why it's called a serverless, or Function as a service.
I'm using Lambda in this project to run code that helps us retrieve data.

The code I added to my function will grab a userID from a trggered event (summiting a userID through a form/field in a website) and queries for a piece of data in DynamoDB that matches that userId. The code also takes of error handling.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-api_a1b2c3d5)

---

## API Gateway

APIs are tools that enable communication between system. There are different types of APIs, like APIs or HTTP or websocket API. My API is a REST API, which means it uses HTTP methods and is compatible with most progamming languages + Lambda.


Amazon API Gateway is an AWS Sevices that helps Developer with creating, Mantaining and monitoring APIs.
I'm using API Gateway in this project to connect our web app user with Lambda function.

When a user makes a request i.e. submits a "Get user Data" button. API Gateway role is to receive the traffic determine whether or not i's authorized, and pass it through to Lambda if is. API Gateway is also a traffic manager for requestes.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-api_m3n4o5p6)

---

## API Resources and Methods

An API is made up of resources, which are diffrent sectons or diffrent parts of the same API. For example, and API could have different sections for retrieving user data vs retrieving messaging data vs retrieving product data in the same app.

Each resource consists of methods, which are specific actions you can take within the resouce in an API. For REST APIs,
methods are based off of HTTP methos i.e. GET (to Retrieve data), POST (to create data), put (to edit data) and DELETE.

I created a GET METHOD that will connect the API gwith our Lambda function. This mean that when an end user makes a request with our e.g. "api.com/users", our API knows to pass the event to our lambda function if the user is retrieving data.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-api_c9d0e1f2)

---

## API Deployment

When you deploy an API, you deploy it to a specific stage. A stage is a snaoshort of your API to manage different API version. I deployed to the production stage, aka 'prod', which is where there is live traffic and users that can access it.

I encountered an error when trying to invoke my production API. The API is connected to a Lambda function, which lacks the necessary permissions to access DynamoDB, likely causing an authentication issue

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-api_3ethryj2)

---

## API Documentation

For my project's extension, I am writing API documentation so other developers to know how to use my API. Otherwise, if developers didn't have instructions, our API night not get used at all. You can write documentation in the API Gateway console.


Once I prepared my documentation, I can publish it to the prod stage. You have to publish your API to a specific stage because different stages have different versions of the same API, so different explantations/requirements would be handy.

My published and downloaded documentation showed me manually written work and some automatically generated documentation from API Gatway. I can upload this into tools like Swagger or Redoc to generate beautiful web pages about my API.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-api_z9a0b1c2)

---

---
