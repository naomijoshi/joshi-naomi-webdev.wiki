# Project Description
## Problem Statement
Automate the process of buying health insurance policies and remove manual intervention of agents in the insurance business.

## Proposed Solution Description
Provide a health insurance website for users that will recommend them insurance products based on their income/diseases, enable them to fill out an application and buy a policy after their application is approved by an approver.

## Objects and relationships in the project
### Domain Objects
* Application
* Policy
* Product
* Health question bank
> Filling an application is based on the product

> An application consists of several health questions

> An application is converted to a policy upon approval


### Human Users
* Buyer / Customer
* Approver
* Admin
* Anonymous user

#### The anonymous user will be able to:
* Get a quote based on his inputs
* View product details
* Read product details
* Search the symptoms of any illness or disease (3rd party)

#### The buyer/customer will be able to:
* Register if he wants to apply for a policy
* Enable save for later option while filling out the application
* CRUD on insurance application
* E-sign the application document

#### The approver/underwriter will be able to:
* Review the application submitted by the customer
* Approve/Reject the application based on health questions

#### The admin will be able to:
* CRUD on approvers
* CRUD on products
* RUD on customers
* CRUD on applications/policies

## Proposed APIs
* DocuSign - for signing the application document
* Health Graphic - gives the symptoms of illness https://developer.healthgraphic.com/
* Google Maps Autocomplete - address filling
* Google Search