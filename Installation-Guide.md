## Riders - An SaaS Platform
Riders is an SaaS (Software-as-a-Service) platform for ridesharing, it features a cross-platform server under node.js runtime, and a client web application written with React.js that can be installed in browsers, and recent mobile platforms.

## System Requirements for Server
**OS**
* Windows 7 SP1 or higher.
* Linux.
* macOS (10.10 Yosemite or higher).
* Unix-like systems other than Linux are not supported but might work.

**Processor**
* 64-bit architecture
* Kernel version 3.10 or higher
* A modern CPU is recommended for performance reasons.

## System Requirements for Client

* Android 4.0 or higher.
* iOS 8 or higher.
* A web browser compatible with Google's JavaScript V8 engine.
* 64-bit architecture.



***

## Building the server
* Download or clone the repository from GitHub.

* Extract the package using 7Zip, WinRAR or similar packaging tools.

* Install node.js 10.16 LTS runtime for your respective operating system from the official site. (https://nodejs.org/)

* Install MongoDB from the official site. (https://www.mongodb.com)

Source files for the server resides in /master/src folder.

### for Windows
* Run the installer for node.js and MongoDB that you've downloaded before, and follow the installer's instructions.
* Start MongoDB Database from its executable (.exe). 
* Open Command Prompt, with `cd` command, traverse to the directory which the downloaded folder is in.
* Using Command Prompt, enter the following instructions:

* ` npm install`
* ` npm run start`


### for Linux and Mac OS X

* Run the installer for node.js and MongoDB that you've downloaded before, and follow the installer's instructions.

* Start MongoDB.

* Open terminal, and install xcode's command-line tools: 

* `$ xcode-select --install`

* Open terminal, with `cd` command, traverse to the directory which the downloaded folder is in.

* Using terminal, enter the following instructions:

* ` npm install`
* ` npm run start`


***

## Building the client

* Download or clone the repository from GitHub.

* Extract the package using 7Zip, WinRAR or similar packaging tools.

* Install node.js 10.16 LTS runtime for your respective operating system from the official site. (https://nodejs.org/)

* Using terminal or Command Prompt, traverse to the folder which the repository is currently in.

*  Install Expo Runtime with the following command:

* `npm install -g expo-cli`

* `expo init`

* `expo start`

* A browser page will open up. In the page, look for the following section:

* Build the web application for your respective platform using the on-screen options,

![Figure 1: expo-cli Build Screen](https://github.com/CankayaUniversity/ceng-407-408-An-SaaS-Platform-for-Ridesharing-Taxi-Cab-Food-Delivery-and-Shipping/blob/master/docs/expo-cli-build.png)

 or run:
* `expo build:ios` or `expo build:android`

## Install Prebuilt Binary files

Following files are prebuilt executables, in your preferred platform, install and just run.

* Server [Windows x64](https)

* Server [Linux x64](https)

* Server [Mac OS x64](https)

* Client Android [.apk](https)

* Client iOS [.ipa](https)

* Live Web Browser [demo](https)

