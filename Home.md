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

By [Rajesh Gudikoti](https://developer.ibm.com/code/community/advocates/ragudiko), [Ramesh Poomalai](https://developer.ibm.com/code/community/advocates/ramesh.poomalai), and [Rich Hagarty](https://developer.ibm.com/code/community/advocates/rich.hagarty)

# Code

* https://github.com/IBM/sms-analysis-with-wks

# Demo

N/A

# Video

* https://youtu.be/lwW97UQj0RM

# Overview

This code pattern describes how to analyze SMS messages with Watson Knowledge Studio (WKS) and Watson's Natural Language Understanding (NLU) capability to extract entities in the data. Current natural language processing techniques cannot extract or interpret data that is domain or industry specific because entities have different meanings in different domains. The best answer to such a problem is IBM's Watson Knowledge Studio. 

The SMS messages provided for this Code Pattern are related to merchants offering special offers to their customers. NLU is capable of extracting some general information from each text, but we want to add the capability to extract out additional specific data, such as what the offer is, who is the merchant, how long is the offer valid, and what is the merchants phone number and website. This can be accomplished by loading sample messages into WKS and training it to recognize entities within each text. The end result is a model that can then be used to process additional messages.   

After completing this code pattern, the user will learn how to:

* Upload a corpus with WKS
* Import types to WKS
* Use WKS to create a model
* Deploy a WKS model to NLU
* Call NLU APIs with a WKS model specified

# Flow

![](https://github.com/IBM/sms-analysis-with-wks/blob/master/doc/source/images/architecture.png)

1. Load type system and corpus files into Watson Knowledge Studio.
2. A user generates a model by training and evaluating data.
3. The WKS model is deployed to Watson NLU.
4. A user provides an SMS message to the app for analysis.
5. The SMS message is analyzed by Watson NLS for processing and returns extracted domain specific entities based on the WKS model are returned.

## Included components

* [Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html): An IBM Cloud service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.
* [Watson Knowledge Studio](https://www.ibm.com/watson/services/knowledge-studio/): Teach Watson the language of your domain with custom models that identify entities and relationships unique to your industry, in unstructured text. Use the models in Watson Discovery, Watson Natural Language Understanding, and Watson Explorer.

## Featured Technologies

* [Artificial Intelligence](https://medium.com/ibm-data-science-experience): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.
* [Java](https://java.com): A secure, object-oriented programming language for creating applications.

# Blog

* http://bit.ly/2x23ye3

# Links

* [Watson Java SDK](https://github.com/watson-developer-cloud/java-sdk)
* [Teaching Watson to think like a subject matter expert](https://developer.ibm.com/dwblog/2018/watson-knowledge-studio-nlp-supervised-machine-learning/)
* [Using IBM Watson Knowledge Studio to Train Machine Learning Models](http://thelousylinguist.blogspot.ca/2017/03/using-ibm-watson-knowledge-studio-to.html)
