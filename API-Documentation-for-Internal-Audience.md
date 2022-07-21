# Table of Contents
1. [Intended Audience](#Intended-Audience)
2. [What is an API?](#what-is-an-api)
3. [Which packages offer API access?](#which-packages-offer-api-access)
4. [What API options do we offer?](#what-api-options-do-we-offer)
5. [What data can be accessed via the API?](#what-data-can-be-accessed-via-the-api)  
a. [BI Export Dataset Columns](#bi-export-dataset-columns)
6. [Which API should the customer use?](#which-api-should-the-customer-use)
7. [Enabling the API for the Customer](#enabling-the-api-for-the-customer)  
a. [REST API](#rest-api)  
b. [BI EXPORT API](#bi-export-api)  
8. [Troubleshooting Reference for BI Export API](#troubleshooting-reference-for-bi-export-api)

# Intended Audience

This document is intended for use by internal Technical Support team members who are unfamiliar with APIs. It is meant to introduce the concept of APIs, provide details on the APIs that our platform offers, show how to enable the APIs for the customer, and give basic troubleshooting for the BI Export API.

# What is an API?

An API (Application Programming Interface) enables an application to fetch data from a server. The application communicates with the server via the API to let the server know what data it needs and in what form. The server then sends the requested data back to the application via the API. Requesting information via the API is known as an “API call”. 

![A diagram of an API workflow. The user makes a call to the API, which interacts with the server and sends the response back to the user.](https://github.com/kelsea-oconnor/portfolio/blob/main/api-diagram.png)

Here are some non-technical resources on understanding what an API is and can do, if you’re brand new to the concept:
* [RESTful API Basics For Non-Technical Founders and Product Managers](https://medium.com/crowdbotics/api-basics-for-non-technical-founders-and-product-managers-10f34ff19b9)
* [How to Use an API: Just the Basics](https://technologyadvice.com/blog/information-technology/how-to-use-an-api/)

We allow certain datasets to be exposed to the API, allowing customers to interact with their data in our platform by making API calls without being in our platform directly. This can help customers automate processes, pull data out of the platform for use in another BI system, build their own integrations to connect to other systems, and more. 

# Which packages offer API access?

Customers can access our platform’s API only if they have purchased the [highest level] package.

# What API options do we offer?

Our platform offers two kinds of APIs:
1. REST API
* Allows the customer to interact with their data in the platform (reading, creating, updating, and deleting)
* REST API requires more technical know-how than BI Export
* Documentation: [link to customer-facing documentation]
2. BI EXPORT API
* Allows the customer to simply read (download) the existing data in fixed datasets (CSV/zip). 
* Does not allow creating, updating, or deleting. 
* Documentation: [link to customer-facing documentation]

# What data can be accessed via the API?

The REST API and BI Export API generally make the same data available. However, the structure of the data is quite different. The REST API allows the user to more precisely choose which data they want (to export, to update, etc.), but it is not structured in a readable way when it is pulled: the user would need to reformat it, usually using an application to transform it into a workable format. It would take many REST API calls to pull the same amount of data as one BI Export call. The BI Export is less flexible on which data is pulled; however, it allows you to export some or all of the customer’s data in fixed, readable files.

1. REST API
* The documentation contains a full overview of what information can be called by the API and the various capabilities: [link to customer-facing REST API documentation]
* The information that can be called by the REST API is very configurable, and the configuration is done by the customer.

2. BI EXPORT API
* The documentation includes a complete list of the possible datasets and the data they will contain: [link to customer-facing BI Export documentation] 
* It is possible to call only specific datasets (eg. just the finance dataset), or to call the whole set (ie. the all.zip file which contains all possible datasets), depending on the call made. If the customer needs more than one dataset, we recommend calling all the datasets, rather than making a separate one for each dataset, for efficiency. 

## BI Export Dataset Columns

The presence and order of the columns in the datasets is fixed, in that there is no way to manipulate, exclude, or reorder the columns or pull only specific data as a part of the BI Export call. The entire dataset will be exported in an order dictated by the system. The datasets include a standard set of columns that are always included in the BI Export. 
 
The position of the columns within the datasets is consistent but may change if columns are added or removed from the dataset if the data model is updated. If the customer is using another program to process the BI Export files after they’ve been exported from the platform, we recommend searching on the column name instead of the column position. Some customers require a specific column order in their datasets if they use automations to process the data post-call, meaning that the Technical Support team will need to inform them if the data model is updated. 
 
Here is an overview of the standard column order of the item dataset:
1. The standard fields that will always be present first in the dataset (eg. [specific field names])
* The standard fields and the order they appear in are listed in the BI Export documentation [link]. 
2. Custom fields configured for the data model
* These fields are ordered alphabetically based on the Field ID

# Which API should the customer use?

Customers may write to the Technical Support team to request information about which API they should use. Below are some of the common questions and scenarios.

| Task | REST API | BI EXPORT API |
--- | --- | --- |
|Customer wants to create, update, or delete item data in our platform| Possible | Not Possible |
|Customer wants to pull data out of our platform to use in a different BI tool or their own data warehouse|Possible, but customer would need to make individual calls for specific data; can’t pull a full dataset easily; data would need to be manipulated into a format that could be imported to another program|Preferred: allows downloading of fixed, human-readable datasets in CSV/zip files which can be imported into the other system|
|Customer wants to create, update or delete finance information in our platform|Not possible. API only allows reading of finance fields.|Not possible. API only allows reading of finance fields.|
|Customer wants to build their own integration between our platform and another system to read, create, update, or delete data in our platform| Possible | Not Possible |
|Customer wants to pull data from our platform in a specific format or order (different than the default configuration)|Not possible: The API output format is not configurable. However, the customer can manipulate the data post-call into another format.|Not possible: Data is pulled and packaged in a fixed way.|
|Customer wants to know if API output is human-readable|Not really: The data is returned in JSON format, which does not provide straightforward data. The expectation is that data pulled by the REST API will need manipulation to make it useful|Yes: The data is returned in CSV files that are human-readable without intervention.|

# Enabling the API for the Customer
## REST API
 
Steps
1. In the Admin settings, navigate to the customer’s Organization page
2. Check the “Enable API” checkbox
3. Click “Save”
 
## BI EXPORT API
 
Steps
1. In the Admin settings, navigate to the profile of the user who will be making BI Export calls
2. Grant the “API Access” role to the user
3. Click “Save” 

# Troubleshooting Reference for BI Export API

The table below contains some common issues experienced by customers and the resolution that the Technical Support team can suggest.

| Issue | Resolution |
| --- | --- | 
|Field(s) are not present in the dataset|Field may not be included in the data model. Update data model to include field. |
|The BI Export call is returning blank datasets|API user password has expired. Customer will need to reset password.|
|The BI Export call is returning a “not found” error in the HTTP client| API call has an error. Confirm call contains correct server, ID and dataset.|
|The BI Export call is returning a “LOCK” error in the HTTP client|Usually indicates the customer is trying to run multiple calls before the first call finishes. Only one call can be processed at a time.|





