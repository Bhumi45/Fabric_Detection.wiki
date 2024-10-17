


## Deployment Guide: Model Deployment as a Web App

This page explains how to deploy the fabric detection model as a web application using AWS Elastic Beanstalk and S3. Follow these steps to set up the infrastructure and successfully deploy the model.

### 1. Project Preparation

Before deploying the web app, ensure that the project is organized and ready for deployment. Your project should have the following components:
- **Model Artifacts**: Saved trained model files.
- **Flask Web App**: The web app that will serve predictions.
- **Dependencies**: `requirements.txt` listing all Python dependencies for the web app.
- **Configuration Files**: Necessary configuration for deployment such as `buildspec.yml`,`.ebextensions` for AWS, and environment variables.

### 2. Setting Up AWS Services



#### A. Create an S3 Bucket
Amazon S3 (Simple Storage Service) will be used to store the model artifacts (like the trained model) and related files.
1. Log in to your AWS Management Console.
2. Navigate to the **S3** service and create a new bucket (e.g., `fabric_detection_model`).
3. Upload your model artifacts and any other necessary files to this bucket.

#### B. Setting Up AWS Elastic Beanstalk
AWS Elastic Beanstalk will host the web app. Here's how to configure and deploy your app:
1. Log in to the AWS Management Console.
2. Navigate to **Elastic Beanstalk**.
3. Click **Create New Application**:
   - Provide a name for the application (e.g., `FabricDetectionApp`).
4. In the next step, select **Create a web server environment**.
5. Choose **Python** as the platform since your Flask app is a Python-based application.
6. Under Presets choose **Single instance (using spot instance)**
7. In the "Configure service access" page:
- "Service Role" : Choose "Use an existing service role"
    - Now go to IAM service from AWS console
    - Go to "Roles" from the sidebar
    - Create a new "Role" named **elastic_beanstalk_fabric_proj** with the following policies : 
`AmazonS3FullAccess`  
`AWSElasticBeanstalkEnhancedHealth` `AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy` `AWSElasticBeanstalkService`
    - Create another new "Role" named **fabric_ebs** with the following policies:
`AmazonS3FullAccess` 
`AWSElasticBeanstalkEnhancedHealth` `AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy` `AWSElasticBeanstalkMulticontainerDocker`
`AWSElasticBeanstalkWebTier`
`AWSElasticBeanstalkWorkerTier`
`CloudWatchLogsFullAccess`


- "Existing Service Roles": Choose the newly created **elastic_beanstalk_fabric_proj** role
- "EC2 instance profile": Choose the newly created **fabric_ebs** role

8. In the "Set up networking, database, and tags" keep everything as default
9. In the "Configure instance traffic and scaling" perform the following steps:
- Under **Instance metadata service (IMDS)** set **IMDSv1** as **Deactivated**
- Under "Capacity" ensure the following configurations:
   - "Environment Type": **Single Instance**
   - "Instances": "Min" - *1* "Max" - 1
   - "Fleet Composition" : Spot instance
   - "Maximum spot price" : Choose **Set your maximum price**
   - "On-Demand Base": Set to **1**
   - "Capacity rebalancing": Turn capacity rebalancing **ON**
   - "Instance Types": Remove the defualt instance types and choose **r5.2xlarge**, **r5.large**, **r5.xlarge**

10. Keep the rest of configurations in the next page as default and Launch the environment.

### 3. Preparing Code for Deployment

#### A. Flask App Setup
Make sure your Flask web app is configured to serve the model for predictions:
1. The Flask app should contain the following files:
   - **app.py**: The main Flask file where the web server runs.
   - **Templates Directory**: If you have HTML pages, include them in the `templates/` folder.
   - **Static Files**: Place any static files (CSS, JS) in the `static/` folder.

#### B. Docker (Optional)
If using Docker, make sure to:
- Include a `Dockerfile` for containerization of your app.
- Define necessary `EXPOSE` commands and environment variables in your Docker configuration.

#### C. Elastic Beanstalk Configuration
Add an `.ebextensions/` directory to your project. This contains configuration files (e.g., `python.config`) to customize the environment.
Example:
```yaml
option_settings:
  aws:elasticbeanstalk:container:python:
    WSGIPath: application:app
