# Betterzon - Software Requirements Specification

## Table of Contents

-   [Betterzon - Software Requirements Specification](#betterzon---software-requirements-specification)

    -   [Table of Contents](#table-of-contents)

    -   [1. Introduction](#1-introduction)

        -   [1.1 Purpose](#11-purpose)
        -   [1.2 Scope](#12-scope)
        -   [1.3 Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
        -   [1.4 References](#14-references)
        -   [1.5 Overview](#15-overview)

    -   [2. Overall Description](#2-overall-description)

        -   [2.1 Vision](#21-vision)

    -   [2.2 Product perspective](#22-product-perspective)

        -   [2.3 User characteristics](#23-user-characteristics)
        -   [2.4 Dependencies](#24-dependencies)

    -   [3. Specific Requirements](#3-specific-requirements)

        -   [3.1 Functionality – Data Backend](#31-functionality--data-backend)

            -   [3.1.1 Read data given over API endpoints](#311-read-data-given-over-api-endpoints)
            -   [3.1.2 Parse data](#312-parse-data)
            -   [3.1.3 Provide data](#313-provide-data)

        -   [3.2 Functionality – User Interface](#32-functionality--user-interface)

            -   [3.2.1 User system](#321-user-system)
            -   [3.2.3 Flashcard boxes](#323-flashcard-boxes)
            -   [3.2.4 Flashcards](#324-flashcards)
            -   [3.2.5 Statistics](#325-statistics)

        -   [3.3 Usability](#33-usability)

        -   [3.4 Reliability](#34-reliability)

            -   [3.4.1 Availability](#341-availability)
            -   [3.4.2 MTBF, MTTR](#342-mtbf-mttr)
            -   [3.4.3 Accuracy](#343-accuracy)
            -   [3.4.4 Bug classes](#344-bug-classes)

        -   [3.5 Performance](#35-performance)

            -   [3.5.1 Response time](#351-response-time)
            -   [3.5.2 Throughput](#352-throughput)
            -   [3.5.3 Capacity](#353-capacity)
            -   [3.5.4 Resource utilization](#354-resource-utilization)

        -   [3.6 Supportability](#36-supportability)

        -   [3.7 Design Constraints](#37-design-constraints)

            -   [3.7.1 Development tools](#371-development-tools)
            -   [3.7.2 Spring Boot](#372-spring-boot)
            -   [3.7.3 ReactJS](#373-reactjs)
            -   [3.7.4 Supported Platforms](#374-supported-platforms)

        -   [3.8 Online User Documentation and Help System Requirements](#38-online-user-documentation-and-help-system-requirements)

        -   [3.9 Purchased Components](#39-purchased-components)

        -   [3.10 Interfaces](#310-interfaces)

            -   [3.10.1 User Interfaces](#3101-user-interfaces)
            -   [3.10.2 Hardware Interfaces](#3102-hardware-interfaces)
            -   [3.10.3 Software Interfaces](#3103-software-interfaces)
            -   [3.10.4 Communications Interfaces](#3104-communications-interfaces)

        -   [3.11 Licensing Requirements](#311-licensing-requirements)

        -   [3.12 Legal, Copyright and other Notices](#312-legal-copyright-and-other-notices)

        -   [3.13 Applicable Standards](#313-applicable-standards)

    -   [4. Supporting Information](#4-supporting-information)

## 1. Introduction

### 1.1 Purpose
This Software Requirment Specification (SRS) describes all specifications for the application "Betterzon". It includes an overview about this project and its vision, detailled information about the planned features and boundary conditions of the development process.

### 1.2 Scope
**The project is going to be realized as a Web Application. Planned functions include:**
- Searching for products, that are also listed on Amazon
- Finding a better price for the searched item
- Finding a nearby store, that has the item in stock
- Registering for the service

### 1.3 Definitions, Acronyms and Abbreviations

| Term     |                                     |
| -------- | ----------------------------------- |
| **SRS**  | Software Requirements Specification |

### 1.4 References

| Title                                                                                                 | Date       |
| ----------------------------------------------------------------------------------------------------- | ---------- |
| [Blog](https://blog.betterzon.xyz/)                                                     | 19/10/2020 |
| [GitHub](https://github.com/Mueller-Patrick/Betterzon)                                                     | 17/10/2020 |
| [Jenkins](https://ci.betterzon.xyz/)                                                 | 19/10/2018 |
| [AngularJS](https://angular.io/)                                                                       | 19/10/2020 |
| [Use Case Diagram](https://raw.githubusercontent.com/Mueller-Patrick/Betterzon/master/doku/use-case-betterzon.png) | 19/10/2020 |

### 1.5 Overview
![Use-Case-Diagram](https://raw.githubusercontent.com/Mueller-Patrick/Betterzon/master/doku/use-case-betterzon.png)
## 2. Overall Description

### 2.1 Vision
We plan to develop a website that provides you with alternative places to buy other than Amazon. In the beginning, it’s just going to be online stores that may even have better prices than Amazon for some stuff, but we also plan to extend this to your local stores in the future. That way, you can quickly see the prices compared to each other and where the next local store is that offers the same product for the same price or maybe even less.

## 2.2 Product perspective
The website consists of four main components:
- Frontend
- Backend
- Database
- Webcrawler

### 2.3 User characteristics
We aim for the same kind of users that amazon has today.
So we need to make sure, that we have a very good useability.

## 3. Specific Requirements

### 3.1 Functionality

#### 3.1.1 Functionality - Frontend
The User interface should be intuitive and appealing. It should be lightweight and not overloaded with features so anyone is easily able to use our service.

#### 3.1.2 Functionality – Backend
The backend should read data from the database and serve it to the frontend.

#### 3.1.3 Functionality – Database
The database stores the findings from the webcrawler. Also a history is stored.

#### 3.1.4 Functionality – Webcrawler
The webcrawler crawls a predefined set of websites to exctract for a predefined list of products.


#### 3.2.1 User system

### 3.3 Usability
We aim for excellent usability. Every person that is able to use websites like amazon should be able to use our website.

### 3.4 Reliability
TBD

#### 3.4.1 Availability
99.642%

### 3.5 Performance
The website should be as performant as most modern websites are, so there should not be any waiting times >1s. The web crawler will run every night so performance won't be an issue here. The website will be usable while the crawler is running as it is just adding history points to the database.

#### 3.5.1 Response time
Response time should be very low, on par with other modern websites.
Max. 50ms

#### 3.5.2 Throughput
The user traffic should not exceed 100 MBit/s.

#### 3.5.3 Capacity
The size of the database should not exceed 100GB in the first iteration.

#### 3.5.4 Resource utilization
We plan to run the service on 2 vServers, one of which runs the webserver and database and both of them running the web crawler.

### 3.6 Supportability
TBD

### 3.7 Design Constraints
TBD

#### 3.7.1 Development tools
IntelliJ Ultimate 
GitHub
Jenkins

#### 3.7.4 Supported Platforms
All platforms that can run a recent browser.

### 3.8 Online User Documentation and Help System Requirements
The user documentation will be a part of this project documentation and will therefore also be hosted in this wiki.

### 3.9 Purchased Components
TBD

### 3.10 Licensing Requirements
TBD

### 3.11 Legal, Copyright and other Notices
TBD

### 3.12 Applicable Standards
We will follow standard code conventions for TypeScript and Python. A more detailed description of naming conventions etc. will be published as a seperate article in this wiki.

## 4. Supporting Information
TBD

