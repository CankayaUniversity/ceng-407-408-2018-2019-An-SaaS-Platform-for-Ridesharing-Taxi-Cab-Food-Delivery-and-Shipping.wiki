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

2. [Architecture Design](#)

2.1 [Class Diagram](#)

2.2 [Architecture Design of Mobile Application](#)

3. [Use Case Realizations](#)

4. [References](#ref)

<a name="intro"/>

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



## 3. Passenger Interface

### 3.1 Main Page
Name: Main Page
Type: Mobile App
Description : This main page is the logged in passenger’s home page. There is a local map, a button and there are two hyperlinks in this page. One of the hyperlinks connects menu page which has four hyperlinks and personal average feedback score which is given by drivers. First hyperlink brings passenger’s past travels. Second hyperling connects to the help page. Third hyperlinks connects to passenger’s payment page. And the last hyperlink brings the settings page. The second hyperlink of main page connects to WHERE page. This page has one label  and one hyperlink. The label brings other saved addresses. The hyperlink is to redirect client side and passenger select a location from local map.  In the client side if passenger slip the local map a button comes up. This button shows the passeger’s current location. 
Operations:
		Name: currentLocation()
		Argument: None
		Returns: Current latitude’s and longitude’s value
		Pre-condition: Loggedd in to the mobile app and turn on the GPS on smart device
		Post-condition: Shows the current location in local map
		Flow of Event: 
			1- The Passenger touch the location button
			2- The relationship between system and google api has been provided
			3- Received longitude and latitude data displayed on local map

		Name: menu()
		Argument: None
		Returns: Hyperlinks
		Flow of Event:
			1- The Passenger touch the label
			2- Hyperlinks appears orderly.

		Name: Where()
		Argument: Passenger’s current location
		Returns: Hyperlinks
		Pre-condition: Turn on GPS on smart device
		Flow of Event: 
			1- The Passenger touch the Label
			2- Data Lists appears orderly






### 3.1.1 Menu Page

Name: Menu
Type: Mobile App
Description: This page has a four hyperlinks and shows average feedback score which is given by drivers. First hyperlink connects to the passenger’s past travels.
Second hyperlinks connects to help page. Third hyperlinks connects to passenger’s payment options. The last hyperlink connects to options page.
Operations:
		Name: travels()
		Argument: None
		Returns: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Your Travel page
		Name: help()
		Argument: None
		Returns: None
		Flow of Event:
			1- The Passenger touchs hyperlinks
			2- The system connects to Help page
		Name: paymentOptions()
		Argument: None
		Returns: None
		Flow of Event:
			1- The Passenger touchs hyperlinks
			2- The system connects to Payment page
		Name: personalOptions()
		Argument: None
		Return: None
		Flow of Event:
			1- The Passenger touchs hyperlinks
			2- The system connects to Settings page










### 3.1.1.1 Your Travels Page

Name: Your Travels
Type: Mobile App
Description: This page has two hyperlink. First one connects to Past Travel Page. The second one connects to Oncoming Travel Page.
Operations:
		Name: pastTravels()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Past Travel Page

		Name: oncomingTravels()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Oncoming Travel page

### 3.1.1.2 Past Travels Page

Name: Past Travels
Type: Mobile App
Description: This page shows Passenger’s past travels as a button orderly. If passenger touch them page brings the detail of travels
Operations:
		Name: detail()
		Argument: Takes ID of travel
		Returns: Travels detail as a JSON packet form.
		Flow of Event: 
			1- The Passenger touchs button
			2- The system connects to database
			3- Shows the detail of travels.











### 3.1.1.3 Oncoming Travels Page

Name: Oncoming Travels
Type: Mobile App
Description: If the passenger order a travel from system system connects to nearest drivers and shows to passenger. And if user accept the travel system takes the ID of driver and takes him/her current location continuously. And shows to passenger.
Operations:
		Name: driverLocation()
		Argument: Takes current location informations of passenger and nearest Drivers ID
		Returns: Drivers current location informations 
		Flow of Event: 
			1- The Passenger touchs button
			2- The system connects google api
			3- Shows the current location informations of drivers continuously

### 3.1.1.2 Help Page

Name: Help
Type: Mobile App
Description: This page has two hyperlink. First one connects to App Using Guide Page. The second one connects to Registration Page.
Operations:
		Name: guide()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to App Using Guide Page
		Name: registration()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Registration Page







3.1.1.2.1 App Using Guide Page

Name:  App Using Guide
Type: Mobile App
Description: This page shows information about system and how to use mobile app. Page shows the information about how to take a trip, how to cancel trip, if trip will cancelled passenger give any payment or dont etc.

3.1.1.2.2 Registration Page

Name:  Registration
Type: Mobile App
Description: This page shows information about how to register as a passenge and driver.

3.1.1.3 Payment Page

Name: Payment
Type: Mobile App
Description: This page has one hyperlink. This hyperlink connects to Add Payment Options page
Operations:
		Name: paymentOptions()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Add Payment Options Page

3.1.1.3.1 Add Payment Options Page

Name:  Add Payment Options 
Type: Mobile App
Description: This page has one hyperlink. This hyperlink connects to Add Credit or Bank Card page
Operations:
		Name: addingCard()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Add Credit or Bank Card Page











3.1.1.3.1.1 Add Credit or Bank Card Page

Name:  Add Credit or Bank Card 
Type: Mobile App
Description: This page has one button. Also this page takes passenger’s bank or credit card information and saves to database. 
Operations:
		Name: adding()
		Argument: Information about passenger’s credit or bank card
		Returns: none
		Flow of Event: 
			1- The Passenger gives his/her card informations.
			2- the passenger touch the button.
			3- The system connects to database and saves passenger’s card information


3.1.1.4 Settings Page

Name: Settings
Type: Mobile App
Description: This page has one hyperlink and one button. The  hyperlink connects to Address Saving Page. The button logout the passenger profile.
Operations:
		Name: addAddress()
		Argument: None
		Return: None
		Flow of Event: 
			1- The Passenger touchs hyperlinks
			2- The system connects to Address Saving Page

		Name: logOut()
		Argument: None
		Returns: None
		Flow of Event: 
			1- The Passenger touchs button
			2- The system logout the passenger.










3.1.1.4.1 Address Saving Page

Name:  Address Saving
Type: Mobile App
Description: This page has one buttons. This button saving addresses which is given by passenger to database.
Operations:
		Name: addingAddress()
		Argument: Address information
		Returns: none
		Flow of Event: 
			1- The Passenger write address’ information
			2- The Passenger touchs th button
			3- The system connects to database and saving address’  information




















3.1.2 Where Page

Name: Where
Type: Mobile App
Description: This Page has one label and one hyperlink. The label brings other saved addresses. The hyperlink is to redirect client side and passenger select a location from local map.
Operations:
		Name: selectAdress()
		Argument: 
		Returns: Hyperlinks
		Flow of Event: 
			1- The Passenger touchs the label
			2- The hyperliks show orderly

		
<a name="ref"/>

## 4. References
* [1]: Clarke, Steven (2004)."Measuring API Usability". Dr. Dobb's. Retrieved 29 July 2016. 
* [2]: What is Software-As-A-Service? Accessed At: https://searchcloudcomputing.techtarget.com/definition/Software-as-a-Service [Retrieved 11 December 2018]
* [3] Amey, A., J. Attanucci, and R. Mishalani. "'Real-Time' Ridesharing – The Opportunities and Challenges of Utilizing Mobile Phone Technology to Improve Rideshare Services." TRB Annual Meeting, 2011. Accessed At: http://ridesharechoices.scripts.mit.edu/home/wp-content/papers/Aamey_11.4161_TRB2011_RealTimeRides_Ver1.pdf [Retrieved 11 December 2018]
* [4] Ludwig, Sean. December 5, 2012. Accessed At: https://venturebeat.com/2012/12/05/mobile-app-usage-tv-web-2012/, study: "Mobile app usage grows 35%, TV & web not so much"