![](https://github.com/naomijoshi/joshi-naomi-webdev/blob/master/UML.png)

## Description
### Customer
A customer is the user who is submitting an application for insurance policy. He can go through the recommendations of the product and then apply for an application.This class contains all the personal and contact details (Contact table) of a customer including the government ID (Government ID table) and ssn he is using to buy a policy.

### Employee
An employee is of 2 types: **approver** and **admin**. This class contains all the login,personal and contact details (Contact table) of an employee including how many applications is the employee working on.

### Product
Product class contains the type of insurance products (eg. whole life policy or term life policy) which are offered to the customer. All the details related to this product is stored in this table
### Questions
This class has all the questions for a particular product. Has a foreign key relationship with product table.

### Application
An application class is the form which is submitted by the customer while applying for a policy. It has a foreign key to the product table

### Policy
An application after being submitted is converted to a policy and stored in the Policy table including details like the term of policy and also the premium

> There are some enum classes other than the classes mentioned above like Gender, Status etc.