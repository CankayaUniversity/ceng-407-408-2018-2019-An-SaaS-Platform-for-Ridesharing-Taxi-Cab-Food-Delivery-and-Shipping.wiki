## System Requirements

### for Server

* Windows 7 SP1 or higher.
* Linux.
* macOS (10.10 Yosemite or higher).
* Unix-like systems other than Linux are not supported but might work.
* 64-bit architecture
* Kernel version 3.10 or higher
* A modern CPU is recommended for performance reasons.

### for Client

* Android 4.0 or higher.
* iOS 8 or higher.
* A web browser compatible with Google's JavaScript V8 engine.
* 64-bit architecture.

## Overview of the Software

Riders, An SaaS Platform is a ridesharing platform that assists pedestrians and overall aims to get improve traffic flow in modern cities. This platform is used in daily transportation and commuting environments to increase communication between drivers and passengers to achieve efficient and safe ridesharing activities. By using modern and open source packages, the platform is upgradeable and easy-to-use.

The platform consists of two main parts, a server to manage transactions and match the users for ridesharing and transportation activities, and a client that runs on modern mobile devices like Android and iOS. Users should register and login to the system with their email accounts, and they can immediately start using the platform. The platform has two main interfaces, one for passengers, one for drivers. Drivers should identify themselves with their National Identification Number. Switch between these interfaces is not possible, an account can be used in only that interface.

## User Walkthrough

### Register

<img src="https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/docs/app-register-page.png" width="200">

In Register Screen, users are expected to fill in the required information for their accounts, the fields are listed below, and can be seen in the figure. After the registration process, users are logged in directly.

| Fields  | Definitions |
| ------------- | ------------- |
| Name  | User's real name  |
| Surname  | User's real surname  |
| Email  | User's preferred email to contact  |
| Password  | User's password for identification |
| City  | User's city for service preference  |
| Phone  | User's phone |


### Login

<img src="https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/docs/app-login-page.png" width="200">

In Login screen, existing users can log in to the system and start using the platform. Email and password are expected from user.

### User Main Interface

After logging in, the users are presented with the below permission request, the current location is needed for the application to run, so the permission must be granted before continue or the application will be unstable.

<img src="https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/docs/app-permissions-page.png" width="200">

Main interface of the program is as follows. The users have a settings bar at the bottom of the screen, for different pages and requests. For the ride requests and ridesharing activities, the user must enter the destination location in the text bar in the upper middle of the screen.

<img src="https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/docs/app-main-interface-page.png" width="200">


After the location search, the user is presented with a number of choices between his/her previous destinations, and the intended location. The destination screen is as follows:

<img src="https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/docs/app-destination.page.png" width="200">
