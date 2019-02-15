# An SaaS Platform for Ridesharing, Taxi Cab, Food Delivery and Shipping
Onur Ata Sarıtaş (c1511049@student.cankaya.edu.tr)

Ömer Alper Odaman (c1511042@student.cankaya.edu.tr)

Onur Dündar Yaldır (c1411066@student.cankaya.edu.tr)

# Table of Contents

#### 1. [Introduction](#intro)
##### 1.1 [Purpose](#purpose)
##### 1.2 [Scope of Project](#scope)
#### 2. [Overall Description](#desc)
##### 2.1 [System Environment](#syse)
##### 2.2 [Users](#users)
##### 2.3 [Operating Environment](#ose)
#### 3. [External Interfaces](#extint)
##### 3.1 [User Interface](#userint)
##### 3.2 [Hardware Interface](#hardint)
##### 3.3 [Software Interface](#softint)
#### 4. [System Features](#sysfeat)
##### 4.1 [Functional Requirements](#funreq)
##### 4.2 [Performance Requirements](#perfreq)
##### 4.3 [Security Requirements](#secreq)
##### 4.4 [Software Quality Attributes](#softquality)
  

# List of Figures

* Figure 1: Menu Use Case Diagram

* Figure 2: Main Menu Use Case Diagram

* Figure 3: Driver Use Case Diagram

<a name="intro"/>

#  1. Introduction

<a name="purpose"/>

## 1.1 Purpose
The purpose of this document is to describe the project called An Saas Platform for Ridesharing Taxi Cab, Food Delivery and Shippping. The project aims to reduce travel time and traffic problem via mobile platform. The mobile platform uses the feedback system to rank passengers and drivers, reduce risk factors and provide a safer and cheaper way to travel. This document contains detailed information about the requirements of the project. Reflect the defined restrictions and recommended software functions. The SRS document also describes how drivers and passengers interact.

<a name="scope"/>

## 1.2 Scope of Project
	
<a name="desc"/>

# 2.0 Overall Description

<a name="syse"/>

## 2.1 System Environment	
This application is a dynamic ridesharing and carpooling application. The user which can be passenger, driver or both. Passenger calls a driver which passenger can select and driver accept passenger for a drive. Users can give feedback to each other users. For drivers the system should confirm the driver’s licence.

<a name="users"/>

## 2.2 Users

### 2.2.1 Passengers

* Passengers must have a smartphone.

* Passengers must know how to use applications.

* Passengers must know how to use wallet systems.

* Passengers must know at English  at least initial level.

### 2.2.2 Drivers

* Drivers must have a driver license.

* Drivers must have a smart phone.

* Drivers must know how to use applications.

* Drivers must know how to use wallet systems.

* Drivers must be never get a traffic ticket for drink and drive.

* Drivers must never suspended from system before.

<a name="ose"/>

## 2.3 Operating Environment

This system will be a web application. So that it can be used every browser. Only internet connection and an updated (for performance) browser needed.On the database side, a database system will be used to design and implement the necessary entities, tables and relations. . Web applications are flexible and has proven performance. Only with a front-end development it can be a mobile application. End of the project system will be a mobile application that is based on web application.

<a name="extint"/>

# 3.0 External Interfaces

<a name="userint"/>

## 3.1 User Interfaces
* A smart phone or a browser include menus like call drive, my wallet, login, logout, sign up also drivers can navigate these menus but drivers will have extra operations

<a name="hardint"/>

## 3.2 Hardware Interfaces
* This project requires a server for server-side operations, databases etc.

<a name="softint"/>

## 3.3 Software Interfaces
* This project requires a internet connection for APIs' and external map APIs, and a database connection for read/write data.

<a name="sysfeat"/>

# 4.0 System Features

<a name="funreq"/>

## 4.1 Functional Requirements

### 4.1.1 Starting Menu

* Login

* Sign Up

* Sign Up with License

* Log Out

**4.1.1.1 Description**

* Sign Up : User must sign up before login

* Sign Up With Licence : Users must Sign up With Licence for being a driver.

* Login : User must login before perform any operations.

* Log out : User must log out after no need to use this application.

![Figure 1: Menu Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/menu_usecase_diagram.png)

**4.1.1.2  Flow Description**

**1. Sign Up**

1.1. User must sign Up with valid informations

1.1.1. If informations are invalid, error message is displayed.

**2. Sign Up With Licence**

2.1. User must sign up with Licence and valid informations if want to be a driver.

2.1.1. If informations are invalid, error message is displayed

2.2. The confirmation waiting from system for being a driver.

**3. Login**

3.1. After sign up user login the system using credentials which created in sign up step

3.1.1. If credentials are invalid, error message is displayed.

3.2. User redirected to main menu.

**4. Log out**

4.1. After using application. User log out from system


### 4.1.2 Main Menu

* Edit Profile

* Call for Drive

* Score Last Travel

* My Wallet

* Accept Drive


**4.1.2.1 Description**
		
* **Edit Profile:** Both passengers and drivers should be able to edit their profile.

* **Call For Driver:** Passengers call drive and select their drivers after that,they are making payment.

* **Score Last Travel:** Both passengers and drivers should be able to give feedback for their last travel.

* **My wallet:** Both passengers and drivers should be able to manage their wallet.

* **Accept Drive:** Only confirmed drivers can accept drives.

![Figure 2: Main Menu Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/passenger_usecase_diagram.png)

### 4.1.2.2 Flow Description

**4.1.2.2.1 Passenger Side**

**1. My wallet**

1.1. Passenger goes the My wallet section and add money first.

1.1.1. If there is an error. Message is displayed.

**2. Edit Profile**

2.1. Passenger goes Edit Profile Menu and Add Informations.

2.1.1. If there is an error. Message is displayed.

**3. Call For a Drive**

3.1. Passenger calls for a drive.

3.1.1. If there is an error. Message is displayed.

3.1.2. Passenger select the driver.

3.1.2.1. If there is an error. Message is displayed.

3.1.3. Passenger pay the payment.

3.1.3.1. If there is an error. Message is displayed.

**4. Score Last Travel**

4.1. Passenger goes score last travel section and gives feedback for last travel.

4.1.1. If there is an error. Message is displayed.
			
**4.1.2.2.2 Driver Side**

**1. Edit Profile**

1.1. Driver adds informations to profile.

1.1.1. If there is an error. Message is displayed.

**2. Accept Drive**

2.1. Driver accepts the drive

2.1.1. If there is an error. Message is displayed.

2.2. Driver provides the service.

**3. My Wallet**

3.1. Driver goes my wallet section and check money.

3.1.1. If there is an error. Message is displayed.

### 4.1.3 Driver Menu

* Preferences

* Service Preferences

* Drive History

* Give Feedback

* Current Travel

* Notifications


**4.1.3.1 Description**

**Preferences:** Drivers can be able to select in this screen, which services they will provide.

**Drive History:** Drivers can be able to list old drives from this screen and give feedback

**Current Travel:** Drivers can be able to access information about current travel like map, billing, navigation etc

**Notifications:** Drivers can be able to access old and new notifications like calling from any passenger, feedback notifications etc…

![Figure 3: Driver Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/Documentation/driver_use_case_diagram.png)

**4.1.3.2 Flow Description**

**1. Preferences**

##### 1.1. Service Preferences

1.1.1. Set which services will be provide

1.1.1.1. If there is an error, message is displayed.

##### 1.2. Set Service Radius

1.2.1. If there is an error, message is displayed.

**2. Notifications**

2.1. Check notifications regularly for if new passenger.

2.1.1. If there is an error, message is displayed.

2.2. Accept Passenger. 

2.2.1. If there is an error, message is displayed.

**3. Current Travel**

3.1. Get the passenger,food or goods to transport.

3.1.1. If there is an error, message is displayed.

**4. Drive History**

4.1. List drives historically and get the information about.

4.1.1. If there is an error, message is displayed.

4.2. If feedbacks are missing, give feedback.

4.2.1. If there is an error, message is displayed.
		
<a name="perfreq"/>

## 4.2 Performance Requirements

The performance of connection between client and server must have high quality without any latency to avoid bad calls for drivers or passengers. Also API’s response speed which are finding routes, meeting drivers and passengers has importance. Transition between menus must be smooth and fast. Authentication module must be fast and reliable.

<a name="secreq"/>

## 4.3 Security Requirements

The feedback & scoring system must be processed attentively for both passengers and drivers security. Also payment system must be a reliable and proven payment system.

<a name="softquality"/>

## 4.4 Software Quality Attributes

#### 4.4.1 Adaptability

* This project is also Software as a Service. Everyone can use this platform with specified roles.

#### 4.4.2 Portability

* This project aims at smart phones.

* The project will be a web app, so it can be used every browser not just smartphones.	

#### 4.3.3 Usability

* There are 2 roles in this project.

1. Passengers

2. Drivers.