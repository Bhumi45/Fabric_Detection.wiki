# Fabric Detection Project

Welcome to the **Fabric Detection Project**! This project aims to develop a machine learning model that can accurately classify various types of fabrics based on their images, including  **corduroy** and **denim**.


## How to Explore This Wiki

This Wiki is structured to guide you through different aspects of the project. Below are the key sections:
- **[How this project was done?](./how-project)**: Understand the various steps followed in the project
- **[Challenges in the project](./challenges)**: The various challenges we encountered and how we solved them in our project.
- **[Understanding the Project Structure](./project-structure)**: Understand how the training and deployment pipelines were created and the logic and techniques behind them.
- **[Literature Review](./Literature-Review)**: Explore the research and scientific papers that laid the foundation for this project. We cover the characteristics of each fabric type and the techniques we’ve explored.
- **[Data Collection](./Data-Collection)**: Learn about the datasets used for training the model.
- **[Image Augmentation](./image_augmentation)**: Learn about the Image Augmentation Techniques used.
- **[Feature Extraction & Engineering](./Feature-Engineering)**: Understand the methods we used to extract important features from fabric images, including Canny edge detection and Local Binary Patterns (LBP).
-- **[Nested Cross-Validation](./cross-val)** : Learn about the technique of cross-validation used for this problem and the reason behind it.
- **[Model Training & Evaluation](./Model-Training-and-Evaluation)**: Dive into the details of the machine learning models we experimented with and the final model evaluation.
- **[Deployment](./Deployment)**: Follow the process of deploying the model as a web app, including setting up the infrastructure using AWS Elastic Beanstalk.

## Key Features of This Project

- **Diverse Feature Extraction Methods**: Use of multiple feature extraction techniques to capture the distinct patterns of corduroy and denim fabrics.
-**Handling Image Variations**: We incorporate image augmentation techniques to make the model resilient to real-world variations
- **In-Memory Processing** - The model processes the images completely in-memory during prediction, avoiding the storage of unnecessary artifacts providing faster predictions and reducing memory overhead.
- **Nested Cross-Validation** - Evaluate model performance rigorously across multiple validation sets, ensuring high reliability in detecting corduroy and denim fabrics.
- **Efficient Error Handling & Logging** - A robust logging and error handling system to debug & resolve errors quickly.
- **Modular Code Structure**: Well-organized codebase with clear separation of concerns ensures updates are be applied to specific parts of the system without affecting the entire codebase, increasing maintainability.
- **Web Application**: User-friendly interface for real-time fabric detection, with image upload functionality.
- **Scalability with Cloud Integration**: The model is integrated with AWS Elastic Beanstalk for deployment and Amazon S3 for storage.

## How to Get Started

If you’re new to the project, we recommend the following steps:
1. **Understand the Literature**: Read through the [Literature Review](./Literature-Review) to familiarize yourself with existing research on fabric detection.
2. **Explore the Code**: Visit the repository to check out the modular codebase and experiment with the model on your own.
3. **Try the Web App**: If you're interested in using the model, check out the [Deployment](./Deployment) section to understand how it is set up as a web application.