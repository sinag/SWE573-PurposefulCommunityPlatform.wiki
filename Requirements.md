# Software Requirements Specification
### Contents:
1. Introduction  
1.1. Purpose  
1.2. Overview  
1.3. Environmental Characteristics  
1.3.1. Hardware  
1.3.2. Software  
1.3.3. Usability  
2. Goals of Implementation  
3. Overall Description  
3.1. Product Functions  
3.2. Platform Users and Characteristics  
3.3. Product Glossary  
4. Requirements  
4.1. Functional Requirements  
4.2. Non-Functional Requirements  
## 1. Introduction
### 1.1. Purpose
This documents provides an overview of the Software Requirements Specification for "SWE-573 Class Project - Social Community" with system characteristics, description, functional and non-functional requirements, behavioral description and questions. The document aims to gather and analyze the specifications of Social Community Platform.
### 1.2. Overview
The document examines the implementation goals in Section 2, overall description in Section 3, functional and non-functional requirements in Section 4.
### 1.3. Environmental Characteristics
#### 1.3.1. Hardware
There are no requirements for a bare-metal server. For ease of use, cloud based service providers will be used. (PaaS and IaS services can be used, leaving out SaaS components)

Candidates for cloud providers:
* Microsoft azure
* Amazon Web Services

#### 1.3.2. Software 
Web Server: Any container supporting Java/Python  
Programming Language: Java/Python  
Database: PostgreSQL/MongoDB  
Frontend: Angular/React/Bootstrap  

In client side, the web application should be reachable from common web browsers with HTML 5.0 support.

#### 1.3.3. Usability
User interfaces of the platform should be friendly enough to enable non-technical people to use the platform from targeted client environment which can be mobile or web application.

## 2. Goals of Implementation
* Develop a timeline to insure milestone dates are met and the project is completed within the established timeline.
* Manage implementation within pre-determined time.
* Follow `SDLC`- Software/System Development Life Cycle
* Follow `Agile` project management practices.

The application development phases include `requirements analysis`(gathering requirements), `design`(high level design and detailed design), `implementation`(development to transfer a design to product), `testing` (unit and integration testing) and `evolution`(deployment and maintenance) phases.

## 3. Overall Description  

### 3.1. Product Functions  
To-Do

### 3.2. Platform Users and Characteristics  
To-Do

### 3.3. Product Glossary  
To-Do

## 4. Requirements  

### 4.1. Functional Requirements 

| Req.No | Short Description | Type | Details |
|--------|:-----------------:|:-----|:--------|
| 4.1.1 | Register | Customer | The platform should allow registration if a user wants to register to system. Name, surname, username, password should be entered. If all fields are valid, then the user should be saved to the user table in database. After successful registration, platform should redirect to login page. |
| 4.1.2 | Database | Product | Database used for the platform should be MongoDB or PostgreSQL


### 4.2. Non-Functional Requirements

| Req.No | Short Description | Details |
|--------|:-----------------:|:--------|
| 4.2.1 | Placeholder | Details |
