# Short title

Fraud Prediction using FP PredictPlus

# Long title

How to use FP Predict Plus operator from Red Hat Market for predicting fraud

# Author

> Provide names and IBM email addresses.

* Sharath Kumar R K  <sharrkum@in.ibm.comm>
* Manjula G. Hosurmath  <mhosurma@in.ibm.com>

# URLs

### Github repo

* [Fraud Prediction using FP Predict Plus](https://github.com/IBM/fraud-prediction-using-FPPredictPlus)

### Other URLs

* NA

# Summary

In this code pattern, we will focus on predicting fraudulent transactions using historical data and demonstrate the automated process of building models using `FP Predict plus operator` from Red Hat Marketplace.

# Technologies

* [Artificial Intelligence](https://developer.ibm.com/technologies/artificial-intelligence/): Any system which can mimic cognitive functions that humans associate with the human mind, such as learning and problem solving.

* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.

* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.

# Description

**`Machine learning`** is a large field of study that overlaps with and inherits ideas from many related fields such as artificial intelligence. The focus of the field is learning, that is, acquiring skills or knowledge from experience. Most commonly, this means synthesizing useful concepts from historical data. As such, there are many different types of learning that you may encounter as a practitioner in the field of machine learning from whole fields of study to specific techniques.

**`Classification`** in machine learning and statistics is a supervised learning approach in which the computer program learns from the data given to it and make new observations or classifications. There are different types of classification like Binary Classification, Multi-Class Classification, Multi-Label Classification. In this tutorial, we will focus on `Binary classification` and the methodology can be extended for other types of classification.

Examples of binary classification problems include:

* Given an example, classify if it is spam or not.
* Given recent user behavior, classify as churn or not.
* Given recent transactions, classify as fraudulent or not.

# Flow

![](https://github.com/IBM/fraud-prediction-using-FPPredictPlus/blob/master/images/architecture.png)

1. User logs into FP Predict Plus platform using an instance of FP Predict plus operator.
2. User uploads the data file in the CSV format to the Kubernetes storage on the platform.
3. User initiates the model building process using FP Predict Plus operator on OpenShift cluster and create pipelines.
4. User evaluates different pipelines from FP Predict Plus and selects the best model for deployment.
5. User generates accurate predictions by using the deployed model.

# Instructions

> Find the detailed steps for this pattern in the [readme file](https://github.com/IBM/offline_order_processing_during_pandemics/blob/master/README.md). The steps will show you how to:

1. Clone the repo
2. Setup Watson Speech to Text
3. Setup Watson Language Translator
4. Setup Watson Knowledge Studio and Natural Language Understanding
5. Setup IBM Db2
6. Add the Credentials to the Application
7. Deploy the Application to Cloud Foundry
8. Analyze the results

# Components and services

* [Red Hat Marketplace](https://marketplace.redhat.com/en-us): A simpler way to buy and manage enterprise software, with automated deployment to any cloud.

* [FP Predict Plus](https://marketplace.redhat.com/en-us/products/fp-predict): An Automated, self learning, and Multi Modeling AI that handles Discrete Target variable, Continuous Target variable and Time series data with no need for coding.

* [Red Hat OpenShift Container Platform](https://www.openshift.com/): Empower developers to innovate and ship faster with the leading hybrid cloud, enterprise container platform.

# Runtimes

* NA

# Related IBM Developer content

> List any IBM Developer resources that are closely related to this pattern, such as other patterns, blog posts, tutorials, etc..

* [Install and setup FP predict Plus operator on OpenShift cluster](https://github.com/IBM/getting-started-with-fppredictplus)
* [Predict customer spend using FP Predict Plus](https://github.com/IBM/predict-customer-spend-using-FPPredictPlus)
