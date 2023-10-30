# Introduction
### Purpose of the system
The purpose of the system we are creating in this project is make an application to easily and reliably perform G-code I/O on CNC Machines1. In order to increase efficiency for a critical processes for our client, Kager Industries.
(From Iteration 3)

### Design goals
* Can take GCODE from the CNC machine and download it as a file to the shared drive
* Can upload files to the CNC machine through the RS-232 serial ports
*(todo)

### Definitions, acronyms, and abbreviations
* GCODE - A language structured as a list of procedural commands that is used to control a CNC machine.

* CNC Machine - Computer Numerical Control Machine (More info in Glossary)

* Serial Ports - a hardware connection for sending and receiving data between devices.

* RS232 - A type of serial port (specifically the 25 pin variant)

* MacOS - More formally known as OSX, MacOS is an operating system developed and marketed by Apple Inc. since 2001. It is the primary operating system for Apple's Mac computers.

* Kager Industries - A swiss automatic machining company and the client for this project

* American Campro Corporation - A sister company to Kager Industries responsible for the development of the previous versions of this program (Saver3, etc)

### References
- Computer Numerical Control - Wikipedia, https://en.wikipedia.org/wiki/Numerical_control

- RS-232 - Wikipedia, https://en.wikipedia.org/wiki/RS-232

- Go Docs - https://go.dev/

- Kager Industries - http://kagerindustries.com/

### Overview

## Current software architecture
The current system was written by Russell Burnett, the lead programmer of *American Campro Corporation* and last updated in 2003. It only runs on Window's XP, and the source code had been thought lost for years after a computer failure, only being rediscovered on an old hard drive very recently. 

This system (Saver3) had functionality for program upload and download, and was written in Microsoft Visual Basic. It had functionality for managing serial communication between an RS-232 serial cable and several types of CNC machines. 

The following machines were supported:

**Citizen Cincom B12s**

<img width="576" alt="Screenshot 2023-10-12 at 3 21 38 PM" src="https://github.com/VisenDev/Saver4/assets/48253336/24be06df-2a5f-438f-bbde-5ac58715858f">




**Citizen Cincom B20s**

<img width="574" alt="Screenshot 2023-10-12 at 3 22 34 PM" src="https://github.com/VisenDev/Saver4/assets/48253336/70793140-0fe2-4ff6-8504-98d081651798">




**Hanwha ML20Hs**

(not pictured)


### The Saver3 Main Menu:

<img width="635" alt="Screenshot 2023-10-12 at 3 14 46 PM" src="https://github.com/VisenDev/Saver4/assets/48253336/5020fa68-14b2-4ef9-8add-b40790d6b2be">

### The Saver3 Upload Menu:

<img width="632" alt="Screenshot 2023-10-12 at 3 17 41 PM" src="https://github.com/VisenDev/Saver4/assets/48253336/0cf6d971-6f4e-442e-828f-d659a2eccb61">

### The Saver3 Download Menu: 

<img width="635" alt="Screenshot 2023-10-12 at 3 17 27 PM" src="https://github.com/VisenDev/Saver4/assets/48253336/c23fde39-0188-4f69-a2de-54da72d6a55e">



## Proposed software architecture

### Overview
The proposed system architecture entails a user-friendly interface, facilitated by the fyne API, enabling users to upload and download GCODE files via serial port communication. GCODE files will be stored in a shared Windows networked folder, with a provided setup script for configuration. User preferences will be cross-platform compatible and stored in a configuration file. Access control involves login credentials, following the Principle of Least Privilege (PoLP) for enhanced security. The system prioritizes simplicity, relying on established practices for data management, and incorporates error handling, logging, and secure network communication. The design allows for modularity and upgradability, ensuring a scalable and robust utility application.

### Subsystem decomposition (Elizabeth)

![Package Diagram](https://github.com/VisenDev/Saver5/assets/145306613/73c1ffd2-6973-4c6e-ab1c-9150ed23c8d7)

### Hardware/software mapping (Elizabeth)

![UMLDeploy](https://github.com/VisenDev/Saver5/assets/145306613/78b0ca96-211c-4187-b324-b712e8077ed3)


### Persistent data management

There will be two main types of persistent data for this application: user configuration settings, and the saved GCODE files. GCODE files will be saved in the shared folder. A Windows networked folder, also known as a shared folder, is a folder that has been set up to be accessed over a network. This setup allows multiple users on the same network to access, modify, and share files within the folder. It's a way of providing centralized storage for files that need to be accessed by different users or device. Our application should also either provide instructions or a script for setting up the required networked folder for GCODE saving.

We chose this method of data management for several reasons. First, it is simple. The simplest solution is often the best. We believed that it would be better for us to spend time implementing the critical parts of our application, rather than needlessly fixing a problem that has already been solved. This approach will also be a lot safer and less buggy than any potential alternative bespoke method of accoplishing this.

User configuration settings will be saved to a configuration file stored in a cross-platform friendly manner. Most likely, the saving of user preferences will be implemented using the built in [fyne api](https://developer.fyne.io/explore/preferences).

### Access control and security

Primarily, access control of the software will be managed simply by having login credentials to the device the computer is running on. Since this application is primarily a utility application, there's not really any harm a malicious actor could cause that they would have been unable to cause once they were already logged onto the device.

To reinforce the security, we advise the client to adopt the principle of least privilege (PoLP), which ensures that each user is given only the specific privileges required for their role and no more. This approach will limit the potential damage a malicious actor can cause if they gain unauthorized access to the system. Thus only employees who need to have access to the device will be given login credentials.

This will help minimize any potential security risk involved with this application. 

### Global software control (Connor)

### Boundary conditions (Connor)
* Startup Condition - The client will startup the application by launching on the appropriate device (most likely a tablet). The application will then load up the GUI and show four options Download, Upload, Debugging and help. 

* Shutdown Condition - To shutdown the application should prompt the client if they had a download or upload going to either close it or wait for it to finish, the user would then be able to close the application after making the decision.

* Error Behavior - Whenever an error occurs the user will be notified with a popup that will tell the user the error. Additionally the user can go to the debugging menu and find issues related to the serial port.

## Subsystem services (Robert)

![UseCaseV3 drawio (1)](https://github.com/VisenDev/Saver5/assets/48253336/c8c30adb-794a-4bff-8165-c98dd3b0e2ef)

## Glossary
1. Computer Numerical Control(CNC) Machine is the automated use of computers to control various tools, including drills, lathes, and 3D printers, transforming materials, into specific shapes without manual operator intervention. [[Wikipedia Link](https://en.wikipedia.org/wiki/Numerical_control)]

2. GCODE is the language which is used to program a cnc machine. It can most easily be compared to an assembly language, except rather than the instructions moving data to and from registers, the instructions move the axes and tools in order to machine parts. 

3. RS232 25 pin serial port is a standard interface for serial communication that enables the transmission and reception of data between various devices using a serial protocol.[[Wikipedia Link](https://en.wikipedia.org/wiki/RS-232)] Typically only 9 out of the 25 pins were used for communication, so what is colloquially know as an RS232 connector is a port that only has 9 pins

## Appendix

1) Controller Data Structure
The controller data structure serves as a crucial component in managing the interactions between the model (data) and the view (user interface) within the MVC architecture. It plays a pivotal role in ensuring the seamless flow of information and the effective execution of backend functionalities.

2) Computer Numerical Control(CNC) Machine is the automated use of computers to control various tools, including drills, lathes, and 3D printers, transforming materials, into specific shapes without manual operator intervention. [[Wikipedia Link](https://en.wikipedia.org/wiki/Numerical_control)]

3) GCODE is the language which is used to program a cnc machine. It can most easily be compared to an assembly language, except rather than the instructions moving data to and from registers, the instructions move the axes and tools in order to machine parts.

4) RS232 25 pin serial port is a standard interface for serial communication that enables the transmission and reception of data between various devices using a serial protocol.[[Wikipedia Link](https://en.wikipedia.org/wiki/RS-232)] Typically only 9 out of the 25 pins were used for communication, so what is colloquially know as an RS232 connector is a port that only has 9 pins

## Project Plan

### 1.1 Issues
1.1.1 Fix Error: FileNotReady when attempting to upload a file on the CNC (Backend) (Bug)
* Description: Users are encountering a "FileNotReady" error during attempts to upload a file on the CNC backend.

### 1.2 Enhancements
1.2.1 Proposal: Add Advanced Debug Menu
* Description: Proposes the addition of an advanced debug menu to enhance debugging capabilities within the application.

1.2.2 Create Progress Bar showing Progress of GCODE upload
* Description: Proposes the creation of a progress bar to visually represent the progress of GCODE uploads, enhancing user feedback.

1.2.3 UI Overhaul
* Description: Proposes a comprehensive overhaul of the user interface (UI) to improve the overall user experience and visual aesthetics.

1.2.4 Upload backend should warn the user if the input document contains invalid characters
* Description: Proposes the implementation of a warning system to alert users when the input document contains invalid characters.

1.2.5 Add functionality that converts Unix text encoding to MSDOS
* Description: Proposes the addition of functionality to convert Unix text encoding to MSDOS, enhancing compatibility.

1.2.6 Create a system to auto-select the most recently used serial port
* Description: Proposes the implementation of a system to automatically select the most recently used serial port, streamlining user interactions.

1.2.7 Add advanced options in Configuration Menu
* Description: Proposes the addition of advanced options within the Configuration Menu to provide users with more control over settings.

1.2.8 Write Backend for GCode Download
* Description: Proposes the development of a backend system to facilitate GCode downloads, enhancing the overall functionality of the application.
