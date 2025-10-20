Indian Currency Classification using Deep Learning

Project Overview

This project implements a vision-based system for the recognition and classification of different Indian paper currency notes (including old, wrinkled, and new notes) using Deep Learning techniques. The core of the system is a Convolutional Neural Network (CNN) model integrated into a Django web application.
The primary goal is to provide efficient, accurate, and optimized results, particularly offering technological support to visually disabled people for identifying genuine currency denominations.

Features
CNN Model: Utilizes a custom CNN architecture for robust feature extraction and classification, achieving a determined training accuracy of 99.86% and testing accuracy of 99.14%.

Web Application: Hosted as a user-friendly web app built with the Django framework.

Prediction: Users can upload a currency image or capture one via a pre-built camera to get the predicted denomination.

Secure Storage: The uploaded image is stored in an Amazon S3 Bucket.

Technologies Used
The application utilizes a robust mix of web and machine learning technologies:
Category,Technology,Description
Backend,"Python, Django",Core application framework and programming language.
Deep Learning,"Keras / TensorFlow, CNN",Framework for building and training the currency classification model.
Database,SQLite3,Default database used during development.
Deployment,Heroku,Platform used for hosting the Flask/Django web application.
Cloud Services,Amazon S3 Bucket,Used for storing user-uploaded images.
Operating System,Windows 10 (64-bit),Supported development and operational environment.
Setup and Installation
Follow these steps to get a local copy of the project running on your machine.

1. Prerequisites
Ensure you have the following software installed:

Python 3.x

Git

A suitable code editor (e.g., VS Code).

2. Clone the Repository
Clone the project repository to your local machine:

Bash

git clone https://github.com/YourUsername/YourRepoName.git
cd YourRepoName
(Replace YourRepoName with the actual name of this repository.)

3. Create and Activate Virtual Environment
It is highly recommended to use a virtual environment to manage dependencies.

For Windows (Command Prompt):

Bash

python -m venv venv
venv\Scripts\activate
4. Install Dependencies
The project relies on libraries such as Django, Keras, TensorFlow, etc. Install them using the provided requirements.txt file (if you have generated one).

Bash

pip install -r requirements.txt
5. Database Setup
Since this is a Django project, you need to run migrations to set up the database structure (db.sqlite3):

Bash

python manage.py makemigrations
python manage.py migrate
6. Create Superuser (Admin)
Create an admin account to access the user activation and prediction settings:

Bash

python manage.py createsuperuser
(Follow the prompts to set username, email, and password.)

7. Run the Application
Start the local Django development server:

Bash

python manage.py runserver
The application will be accessible at: http://127.0.0.1:8000/

Project Modules
The application is structured around three main user modules:

User Module: Allows users to register (must be activated by Admin), login, and access the Prediction Form to upload images for currency analysis.

Admin Module: Allows the administrator to login, activate new user accounts, and view user details and system predictions/scores.

Machine Learning Module (CNN): Handles the core classification logic, including:

CNNs: Feature extraction and classification.

Data Augmentation: Used during training to prevent overfitting.

Dropout: Implemented in the CNN model to enhance redundancy and model robustness.

Further Enhancements (Future Scope)
The following areas are identified for future development:

Improved Model Architectures: Exploring Attention Mechanisms or Capsule Networks for enhanced accuracy.

Explainable AI (XAI): Incorporating methods to visualize the regions of the currency note that contribute most to the prediction.

Real-time Optimization: Adapting the model for deployment on resource-constrained devices (e.g., mobile phones) through Quantization and Pruning.

Continual Learning: Implementing techniques to allow the model to adapt to new currency variations or changes over time.

Authors
Mohammed Abdul Ghani - (Developer/Researcher) - [MdAbdulGhani-lab]
