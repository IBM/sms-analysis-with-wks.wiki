# Short Name

Analyzing SMS messages with Watson Knowledge Studio

# Short Description

This code pattern demonstrates how Watson Knowledge Studio can be used to build a custom model to better categorize SMS message content. This model supplements the capabilities already provided by Watson Natural Language Understanding.

# Offering Type

Cognitive 

# Introduction

In this developer journey we will guide the user to develop a solution using Watson Knowledge Studio and Watson Natural Language Understanding. Specifically, it will take the user through the steps to complete the following tasks:

1. Using Watson Knowledge Studio to create and train the machine learning model using human annotated documents.
2. Integrating the machine model into a NLU service.
3. Extracting domain specific entities using this NLU service.

# Author

By [Rajesh Gudikoti](https://www.linkedin.com/in/rajesh-gudikoti-2b20028/) and [Rich Hagarty](https://developer.ibm.com/code/community/advocates/rich.hagarty)

# Code

* https://github.com/IBM/sms-analysis-with-wks

# Demo

N/A

# Video

!!! COMING

# Overview

This code pattern describes how to analyze SMS messages with Watson Knowledge Studio (WKS) and Watson's Natural Language Understanding (NLU) capability to extract entities in the data. Current natural language processing techniques cannot extract or interpret data that is domain or industry specific. The data (entities) represent different meaning in different domains. The best answer to such a problem is IBM's Watson Knowledge Studio. 

The SMS messages provided for this Code Pattern are related to merchants offering special offers to their customers. NLU is capable of extracting some general information from each text, but we want to add the capability to extract out additional specific data, such as what the offer is, who is the merchant, how long is the offer valid, and what is the merchants phone number and website. This can be accomplished by loading sample messages into WKS and training it to recognize entities within each text. The end result is a model that can then be used to process additional messages.   

After completing this code pattern, the user will learn how to:

* Upload a corpus with WKS
* Import types to WKS
* Use WKS to create a model
* Deploy a WKS model to NLU
* Call NLU APIs with a WKS model specified

# Flow

![](https://github.com/IBM/sms-analysis-with-wks/blob/master/doc/source/images/architecture.png)

1. The user provides the client with an SMS message to be analyzed.
2. The client sends the SMS to Watson NLU for analysis, specifying which machine learning WKS model to use.
3. Watson NLU extracts the domain specific entities and returns the results to the client.
4. The client renders the results to the user.

## Included components

1. Watson Knowledge Studio
2. Natural Language Understanding

* [Watson Visual Recognition](https://www.ibm.com/watson/developercloud/visual-recognition.html): Visual Recognition understands the contents of images - visual concepts tag the image, find human faces, approximate age and gender, and find similar images in a collection.
* [IBM Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.

## Featured Technologies

* [Artificial Intelligence](https://medium.com/ibm-data-science-experience): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.
* [Java](https://java.com): A secure, object-oriented programming language for creating applications.

# Blog

* http://bit.ly/2x23ye3

# Links

*