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
This documents provides an overview of the Software Requirements Specification for "SWE573 Class Project - Purposefull Community Platform" with system characteristics, description, functional and non-functional requirements, behavioral description and questions. The document aims to gather and analyze the specifications of Purposefull Community Platform.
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
| 4.1.2 | Database | Product | Database used for the platform should be MongoDB or PostgreSQL |
| 4.1.3 | Programming Language | Product | Programming language used to implement the platform should be Java or Python |
| 4.1.4 | Roles | Customer | Platform should have two different user roles. 1) Community builder - Can define data types, create new topics 2) Community user - Can join topics, can create content on predefined data types |
| 4.1.5 | Content Evolution | Customer | Community knowledge should be changeable |
| 4.1.6 | Default Data Type | Customer | Predefined data type will be textbox |
| 4.1.7 | Custom Data Types | Customer | Community builders can select from custom data types (image,audio,video,text,enumeration,email,uri,date) |
| 4.1.8 | Recommendation | Customer | When creating a new topic, recommendations from wikidata services will be used to relate topics to wikidata content using entered query text |
| 4.1.9 | Front-end | Product | Platform front-end can be mobile or web application |
| 4.1.10 | Behaviour 1 | Customer | Customer wants users of this platform to be able to use stored content on a topic to accumulate data - global map to see all birds for bird watching example |
| 4.1.11 | Behaviour 2 | Customer | Customer wants users of this platform to be able to get required information quickly on a structured data - matching disaster victims with donations example
| 4.1.12 | Cloud Hosting | Product | Project site should be hosted on the cloud and accessible any time |


### 4.2. Non-Functional Requirements

| Req.No | Short Description | Type | Details |
|--------|:-----------------:|:-----|:--------|
| 4.2.1 | Placeholder | Type | Details |
