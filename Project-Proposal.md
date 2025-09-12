## Project Overview

Welcome to the Predictive-Lifestyle-Project wiki!

Our team is developing a web-based application that predicts a user's health outcomes based on their lifestyle choices using machine learning models. By analyzing user-inputted data and training our models on publicly available datasets, the application will provide personalized insights and recommendations to promote healthier living.

## Requirements
We will develop an MVC web application using Visual Studio and ASP.NET. This structure will allow users to input their data regularly through user-friendly forms managed by the View. The Controller will handle the flow of data between the user interface and backend logic, while the Model will connect to a SQL Server database to store user inputs, predictions, and other relevant data. Machine learning will be implemented using Python-based models, which will be trained externally and integrated into the ASP.NET application via a RESTful API or microservice. If time permits, we are also interested in exploring a mobile app interface to expand accessibility.

### Predictive Modeling
We will use SQL Server Management Studio (SSMS) or MySQL to manage our data. The database will include tables for training datasets, user inputs, user profiles, and other application-related data. This structure will support both the predictive modeling and user experience components of the app.

Libraries we will use:
* Pandas
* scikit-learn
* XGBoost
* NLKT or spaCy

Models we may use:
* Logistic Regression
* Random Forest
* Neural Networks

## Feasability

One challenge we anticipate is finding a suitable dataset to train our models. We are considering two options:

Using a public dataset: 
* This approach requires less planning but may not be tailored to our specific needs.

Creating our own dataset and using AI to populate it: 
* This allows for more customization but will require additional planning and effort.

Another challenge will be integrating our Python-based machine learning models into the ASP.NET application. While our team is proficient in both Python and ASP.NET, we have limited experience combining the two, which may require additional research and testing.

If we decide to implement mobile app functionality, we expect further challenges. None of us have prior experience in mobile development, but we are eager to learn. This will involve understanding how to integrate the front-end and back-end in a mobile environment and ensuring seamless interaction with the database.