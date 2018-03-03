# Short Name

Analyzing SMS messages with Watson Knowledge Studio

# Short Description

This code pattern demonstrates how Watson Knowledge Studio can be used to build a custom model to better categorize SMS message content. This model supplements the capabilities already provided by Watson Natural Language Understanding.

# Offering Type

Cognitive 

# Introduction

In this developer journey we will guide to develop solution using wks-nlu. Post understanding this wiki user will be able to perform the below tasks.

1. Using Watson Knowledge Studio user can create and train the machine learning model using human annotated documents.
2. User will be able to integrate the machine model into NLU service.
3. User can extract domain specific entities using this NLU service.

# Author

By [Steve Martinelli](https://developer.ibm.com/code/community/advocates/stevemar)

# Code

* https://github.com/IBM/watson-and-salesforce

# Demo

N/A

# Video

* https://www.youtube.com/watch?v=MyNiHnVgZ1s

# Overview

In November 2017 IBM announced the availability of the new Watson Salesforce SDK, it is just one of the many exciting things resulting from the IBM & Salesforce partnership. An SDK is an important tool in a developer's toolbox. The Watson Salesforce SDK allows Salesforce developers to integrate Watson AI into their Salesforce applications more easily than ever before. In simple terms, its a bunch of pre-packaged code that developers can use to quickly to properly access the Watson APIs. Using an SDK saves a developer immeasurable time and frustration. Integrating Watson using the Apex codebase typically requires hundreds of lines of code to be written. Using the SDK, you can accomplish the same feat with as few as five lines of code! 

In this code pattern we will be using the new [Watson Salesforce SDK](https://github.com/watson-developer-cloud/salesforce-sdk) by interacting with various Watson APIs in [Apex](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_intro_what_is_apex.htm), a Salesforce specific programming language. The Watson Salesforce SDK currently supports:

* IBM Conversation V1
* IBM Discovery V1
* IBM Language Translator V2
* IBM Natural Language Classifier V1
* IBM Natural Language Understanding V1
* IBM Personality Insights V3
* IBM Speech To Text V1
* IBM Text To Speech V1
* IBM Tone Analyzer V3
* IBM Visual Recognition V3

When the reader has completed this code pattern, they will understand how to:

* Create a Salesforce account.
* Install the Watson Salesforce SDK.
* Use the Watson Salesforce SDK to make calls to Watson Visual Recognition, Watson Discovery, and Watson Tone Analyzer APIs.
* Use the Lightning UI debugger to view the results of the APIs.

# Flow

![](https://raw.githubusercontent.com/IBM/watson-and-salesforce/master/images/architecture.png)

1. User will feed the sms from which he wants to extract entity info from sms.
2. The offer, offer period, merchant etc are fetched as json.

## Included components

1. Watson Knowledge Studio
2. Natural Language Understanding

* [Watson Visual Recognition](https://www.ibm.com/watson/developercloud/visual-recognition.html): Visual Recognition understands the contents of images - visual concepts tag the image, find human faces, approximate age and gender, and find similar images in a collection.
* [IBM Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.
* [IBM Watson Tone Analyzer](https://www.ibm.com/watson/developercloud/speech-to-text.html): Uses linguistic analysis to detect communication tones in written text.

## Featured Technologies

* [Salesforce DX](https://login.salesforce.com): An integrated, end-to-end platform designed for high-performance agile development.
* [Apex](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dev_guide.htm): A strongly typed, object-oriented programming language that allows developers to execute flow and transaction control statements on the Lightning Platform server, in conjunction with calls to the API.

# Blog

* https://developer.ibm.com/code/?p=32176&preview=1&_ppp=97a6584e56

# Links

* [Demo on Youtube](https://www.youtube.com/watch?v=MyNiHnVgZ1sI)
* [Blog introducing the IBM Watson SDK for Salesforce](https://developer.salesforce.com/blogs/2017/11/introducing-ibm-watson-sdk-salesforce.html)
* [Lab about Watson Disovery with the Watson Salesforce SDK](https://github.com/watson-developer-cloud/salesforce-sdk/tree/master/examples/discovery)
* [Lab about Watson Conversation with the Watson Salesforce SDK](https://github.com/watson-developer-cloud/salesforce-sdk/tree/master/examples/conversation)
* [Useful SXFD CLI commands](http://matheusgoncalves.com/salesforce-dx-useful-cli-commands/)
* [How to enable Dev Hub in your production Salesforce org](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_enable_devhub.htm)
