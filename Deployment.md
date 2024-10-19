


## Deployment Guide: Model Deployment as a Web App

This page explains how to deploy the fabric detection model as a web application using AWS Elastic Beanstalk, CodePipeline and S3.
This deployment process to AWS cloud may include charges of $5 - $6 .  
**If you want to just run the Flask web application for prediction on your local server then refer to our [Deployment Branch](https://github.com/Parthsarthi-lab/Fabric_Detection/tree/deployment_pipeline).** 


### 1. Project Preparation

Before deploying the web app, ensure that the project is organized and ready for deployment. Your project should have the following components:
- **Model Artifacts**: Saved trained model files.
- **Flask Web App**: The web app that will serve predictions.
- **Dependencies**: `requirements.txt` listing all Python dependencies for the web app.
- **Configuration Files**: Necessary configuration for deployment such as `buildspec.yml`,`.ebextensions` for AWS, and environment variables.

### 2. Setting Up AWS Services

#### A. Setting Up AWS Elastic Beanstalk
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

#### B. Create an S3 Bucket
Amazon S3 (Simple Storage Service) will be used to store the model artifacts (like the trained model) and related files.
1. Train the final model on the entire training data using the Training pipeline. The model will be saved in `artifacst/model_trainer/final_model.joblib` and the feature engineering pipeline will be saved at `artifacts/feature_engineering/pipeline.joblib`
2. Create an Amazon S3 bucket using the default configurations and upload these artifacts into the S3 bucket.

#### C. Create an AWS CodePipeline:

1. "Create Options": Select **Build Custom Pipeline**
2. Enter a pipeline name
3. Create a new service role
4. "Source Provider": **GitHub (Version 1)**
5. Connect to your GitHub repository
6. "Build Providers": **Other Build Providers**
7. Select **AWS CodePipeline**
8. Create a new Project
    - Give a Project name
    - Select "Source Provider" as **GitHub**
    - "Repository" : Select **Repository in my GitHub Account**
    - Under "Buildspec", choose "Build specifications" as **Use a buildspec file**
    - Keep everything else to the default configurations.
9. "Deploy Provider": **AWS ElasticBeanstalk**
    - Choose your ElasticBeanstalk ""application" & "environment" for this project
10. Launch the CodePipeline

### 3. Preparing Code for Deployment

#### A. Flask App Setup
Make sure your Flask web app is configured to serve the model for predictions:
1. The Flask app should contain the following files:
   - **app.py**: The main Flask file where the web server runs.
   - **Templates Directory**: If you have HTML pages, include them in the `templates/` folder.
   - **Static Files**: Place any static files (CSS, JS) in the `static/` folder.

#### B. Elastic Beanstalk Configuration
Add an `.ebextensions/` directory to your project. 

1. Create a  configuration file `python.config`. This file can include various options like installing additional packages, setting environment variables, configuring Python versions, and adjusting other platform settings. Now write the following code:

```yaml
option_settings:
  "aws:elasticbeanstalk:container:python":
    WSGIPath: deployment.app:app   # Our app.py is located inside deployment/app.py

# If your app.py is in the root project directory write `WSGIPath: application:app`. 
# If this does not work write `WSGIPath: application:application` and change the name of your app.py to application.py
```

2. Create a file `00_packages.config`. The `00_packages.config` file is a configuration file in the .ebextensions directory used in AWS Elastic Beanstalk environments to specify system-level packages and dependencies that need to be installed on the instances running your application. 
Now write the following code:

```yaml
packages:
  yum:
    mesa-libGL: []
    mesa-libGL-devel: []
    mesa-libGLU: []
    libjpeg-turbo: []
```