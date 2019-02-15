<!---
2.3 Interface for Drivers ve 2.1 Class Diagram için Description yazılacak

1.4 Motivation için projenin avantajları yazılacak.
-->

# An SaaS Platform for Ridesharing, Taxi Cab, Food Delivery and Shipping
Onur Ata Sarıtaş (c1511049@student.cankaya.edu.tr)

Ömer Alper Odaman (c1511042@student.cankaya.edu.tr)

Onur Dündar Yaldır (c1411066@student.cankaya.edu.tr)

## Table of Contents

1. [Introduction](#intro)

1.1 [Purpose](#purp)

1.2 [Scope of this Project](#scope)

1.3 [Glossary](#glos)

1.4 [Motivation](#mot)

2. [Architecture Design](#arch)

2.1 [Class Diagram](#class)

2.2 [Interface for Passengers](#pass)

2.3 [Interface for Drivers](#driv)

2.4 [Activity Diagram](#act)

3. [Use Case Realizations](#use)

3.1 [Components of Mobile Application](#comp)

3.1.1 [GUI Design](#gui)

3.1.2 [Client Design](#clt)

3.1.3 [System API Design](#api)

4. [References](#ref)

<a name="intro"/>

## List of Figures

Figure 1: Main Page Interface for Passenger
Figure 2: Class Diagram
Figure 3: Main Interface Flowchart for Drivers
Figure 4: Activity Diagram for the Application
Figure 5: Use Case Realizations of the System

## 1. Introduction

<a name="purp"/>


### 1.1. Purpose
The purpose of this document is to describe the implementation of the “Riders on the Storm: An SaaS Platform for Ridesharing, Taxi Cab, Food Delivery and Shipping” application described in the Project Proposal Document. The application is designed to be used in ridesharing, food delivery, shipping and taxi cab activities.

<a name="scope"/>
           
### 1.2. Scope of this Project
This document describes the implementation details of the Riders on the Storm application. The application will consist of 2 major parts. First part will be the application interface for mobile devices, this interface will consist of two parts, one for passengers, one for drivers. Second part is the server API for these interfaces mentionated above to communicate and coupling. This diagram also consists of Flow Chart Diagram, Class Diagram and Use Case Diagrams. Every figure serves the purpose of explaining design details.

<a name="glos"/>
	
### 1.3. Glossary

| Terms  | Definitions |
| ------------- | ------------- |
| API  | A set of subroutine definitions, communication protocols, and tools for building software. [1]  |
| SaaS (Software-as-a-Service) Platform  | A software distribution model in which a third-party provider hosts applications and makes them available to customers over the Internet. [2]  |
| Peer-to-peer Ridesharing  | A service that arranges one-time shared rides on very short notice. [3]  |
| Mobile Application  | A computer program or software application designed to run on a mobile device such as a phone/tablet or watch. [4]  |
| React Framework  | A JavaScript library for building user interfaces.  |
| React Native  | A framework for building native apps using React Framework.  |

<a name="mot"/>

### 1.4 Motivation

As discussed in Literature Review, ridesharing is a growing area of transportation that has gained popularity with the widespread usage of smartphones and online payment systems. Several companies has made use of this vacancy in transportation methods. These applications removes communication issues between drivers’ and passengers’, using cutting-edge algorithms for vehicle routing and passenger stops they provide optimized routes and solves disputes with their feedback systems and mobile payment options.
 
<!---
buraya bizim uygulamanın avantajları listelenecek yıldızlı şekilde
-->

<a name="arch"/>

## 2. Architecture Design

<a name="class"/>

### 2.1 Class Diagram

![Figure 2: Class Diagram for Application](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/Class%20Diagram.png)

<a name="pass"/>

### 2.2 Interface for Passengers

**Description:** This main page is the logged in passenger’s home page. There is a local map, a button and there are two hyperlinks in this page. One of the hyperlinks connects menu page which has four hyperlinks and personal average feedback score which is given by drivers. First hyperlink brings passenger’s past travels. Second hyperlink connects to the help page. Third hyperlinks connects to passenger’s payment page. And the last hyperlink brings the settings page. The second hyperlink of main page connects to WHERE page. This page has one label  and one hyperlink. The label brings other saved addresses. The hyperlink is to redirect client side and passenger select a location from local map.  In the client side if passenger slip the local map a button comes up. This button shows the passenger’s current location. 



![Figure 1: Main Interface Flowchart for Passenger](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/Passenger%20Flowchart.png)

<a name="driv"/>

### 2.3 Interface for Drivers

**Description:** This main page is logged in driver’s home page. There are 4 hyperlinks for notifications for new passengers to accept and feedback notifications, a preferences hyperlink redirects a 2 new hyperlinks that redirects service preferences and set service status.Other hyperlinks in mainpage are drive history which is list old drives chronological and Current Travel hyperlink shows information about live travel session.

![Figure 3: Main Interface Flowchart for Drivers](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/Driver%20Flowchart.png)

<a name="act"/>

### 2.4 Activity Diagram

Activity Diagram describes the dynamic aspects of the system. First, Users should register to the system, giving their personal information. There are two options for registering, they can be drivers or passengers. After passenger is selected, the system should check the passenger information validity, if they are signed up before or not. After driver is selected, the system requires National Identification Number to check for traffic tickets for drinking and driving. After the security check the system pulls up the Main Interface respectively.

In Main Interface, Drivers should specify their preferences for their requested service types and service radius. The system pushes the driver to a queue and the driver is ready to go.

In Passenger side, Users picks their service type and arrive locations. After the system validates the arrive location for errors, the System matches drivers and passengers for the current process. Checks if the match is blacklisted, if not, match occurs.

After the transaction happens, the system takes feedback from both parties, and decide to blacklist the match or not. 

![Figure 4: Activity Diagram for the Application](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/Activity%20Diagram.png)

<a name="use"/>

## 3. Use Case Realizations

![Figure 5: Use Case Realizations of the System](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/Use%20Case%20Realizations.png)

<a name="comp"/>

### 3.1 Components of Mobile Application

In the above Figure, the components of the application is demonstrated. The system consist of three major components, GUI Design, Client Design and System API Design. 

<a name="gui"/>

#### 3.1.1 GUI Design

The GUI Design focuses on making an interface with a focus on looks. It provides an interaction between the user and application. It is composed of Register/Login Menu, Interfaces for botw Passengers and Drivers, Feedback Menu, Travel Menu and Payment Menu. The User will start the application in Register/Login Menu, and continue onwards to the Main interfaces, and after transactions, Travel, Feedback and Payment Menus.

<a name="clt"/>

#### 3.1.2 Client Design

The Client Design comprises of Communication and Payment methods. The Application should be able to communicate with the system's API, to handle location, match and feedback methods. Payment methods can be handled by third parties such as PayPal or Google Wallet.

<a name="api"/>

#### 3.1.3 System API Design

The System API Design is the core of the application. The system will handle all location and matchmaking systems, feedbacks and payment regulations. Also the system should handle the Users information in a database. 
		
<a name="ref"/>

## 4. References
* [1]: Clarke, Steven (2004)."Measuring API Usability". Dr. Dobb's. Retrieved 29 July 2016. 
* [2]: What is Software-As-A-Service? Accessed At: https://searchcloudcomputing.techtarget.com/definition/Software-as-a-Service [Retrieved 11 December 2018]
* [3] Amey, A., J. Attanucci, and R. Mishalani. "'Real-Time' Ridesharing – The Opportunities and Challenges of Utilizing Mobile Phone Technology to Improve Rideshare Services." TRB Annual Meeting, 2011. Accessed At: http://ridesharechoices.scripts.mit.edu/home/wp-content/papers/Aamey_11.4161_TRB2011_RealTimeRides_Ver1.pdf [Retrieved 11 December 2018]
* [4] Ludwig, Sean. December 5, 2012. Accessed At: https://venturebeat.com/2012/12/05/mobile-app-usage-tv-web-2012/, study: "Mobile app usage grows 35%, TV & web not so much"