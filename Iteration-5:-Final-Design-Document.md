# Introduction
**Project Title:** Saver5 <br/>
**Team Name:** The Motlmen <br/>
**Members:**
   * Robert Burnett
   * Eduardo Palacios
   * Elizabeth Salyards
   * Connor Bumann

### Purpose of the system
The purpose of the system we are creating in this project is make an application to easily and reliably perform G-code I/O on CNC Machines1. In order to increase efficiency for a critical processes for our client, Kager Industries.

### Design goals
The application should have these design goals in mind.
* Can take GCODE from the CNC machine and download it as a file to the shared drive
* Upload files to the CNC machine through the RS-232 serial ports
* Configure the RS-232 serial ports.
* Can use a debugging menu to find issues with serial ports.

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

### Subsystem decomposition

![PackageDiagram](https://github.com/VisenDev/Saver5/assets/145306613/4e19a6c7-cebb-4051-b9f3-b3a9c4bb73a5)

### Hardware/software mapping (Elizabeth)

![DeployDiagram](https://github.com/VisenDev/Saver5/assets/145306613/5407b8c4-22bf-48d3-b7fc-bc331b57be27)


### Persistent data management

Our application will manage data without an SQL database by using a shared folder for GCODE files and a configuration file for user settings.

GCODE files will be stored in a Windows networked shared folder, accessible by multiple users on the same network to facilitate centralized file access and management. We will provide guidance or a script to help users set up this shared folder for storing GCODE files.

User settings will be saved in a configuration file, utilizing the [fyne api](https://developer.fyne.io/explore/preferences) for compatibility across different platforms.

We chose a shared folder for its simplicity, allowing us to focus on developing the application's core features, ensuring stability and minimizing potential bugs compared to custom solutions.

![PersistantData drawio (1)](https://github.com/VisenDev/Saver5/assets/48253336/20f24d80-c5be-4f65-9b2b-47711e536132)


### Access control and security

Primarily, access control of the software will be managed simply by having login credentials to the device the computer is running on. Since this application is primarily a utility application, there's not really any harm a malicious actor could cause that they would have been unable to cause once they were already logged onto the device.

To reinforce the security, we advise the client to adopt the principle of least privilege (PoLP), which ensures that each user is given only the specific privileges required for their role and no more. This approach will limit the potential damage a malicious actor can cause if they gain unauthorized access to the system. Thus only employees who need to have access to the device will be given login credentials.

This will help minimize any potential security risk involved with this application. 

### Global software control
The system is created by having multiple components that are put into the user interface. Requests for the client will come from the designated user interface component for each type of request (Download, Upload, Configure, etc). For example if the user is on the Download menu and clicks on the Upload menu the user interface will be updated accordingly and synced.

### Boundary conditions
* Startup Condition - The client will startup the application by launching on the appropriate device (most likely a tablet). The application will then load up the user interface and show four options Download, Upload, Debugging and help. 

* Shutdown Condition - To shutdown the application should prompt the client if they had a download or upload going to either close it or wait for it to finish, the user would then be able to close the application after making the decision.

* Error Behavior - Whenever an error occurs the user will be notified with a popup that will tell the user the error. Additionally the user can go to the debugging menu and find issues related to the serial port.

## Subsystem services (Robert)

### MODEL

![ModelClassDiagram drawio](https://github.com/VisenDev/Saver5/assets/48253336/6c4aee1e-7c5c-474f-b813-733ee07e1f0f)

 <br/>
 <br/>

### VIEW

![ViewDiagram drawio](https://github.com/VisenDev/Saver5/assets/48253336/45f4baa2-8f7f-4bf1-8863-f60dcbb49bfd)

 <br/>
 <br/>

### CONTROLLER

![ControllerDiagram drawio](https://github.com/VisenDev/Saver5/assets/48253336/c4cb1e46-2705-4d87-a593-c3d7a670e398)

 <br/>
 <br/>

### OVERALL

![ClassDiagramV2 drawio](https://github.com/VisenDev/Saver5/assets/48253336/51a354e4-bc38-4885-a2da-e2c4c24368db)

## Implementation

As we are following [recommended Go project layout](https://github.com/golang-standards/project-layout) we won't have a `src` subfolder or other sub folders. Since most of our Subsystems will be mostly selfcontained in a single file, it will make things simpler and more straightforward to keep them all the projects base directory

The current files and their contents are listed here. All were primarily written by Robert B

View Subsystem:
- `main.go` holds the program startup code, as well as important data structures like `SerialConfig`
- `upload.go` holds the ui for the upload menu
- `config.go` holds the ui for the config menu
- `download.go` holds the ui for the download menu
- `help.go` holds the ui for the help menu

Model Subsystem:
- `model.go` holds the system mode and upload/download backend

Controller Subsystem:
- future implementations

Planned files:
- `controller.go`: Will implement the controller - Responsibility of Robert
- `debug.go`: Implement some sort of debugging functionality for testing - Responsibility of Robert
- `driver.go`: Implement a system to help the user install serial port drivers on windows - Responsibility of Robert

## Appendix
1) Computer Numerical Control(CNC) Machine is the automated use of computers to control various tools, including drills, lathes, and 3D printers, transforming materials, into specific shapes without manual operator intervention. [[Wikipedia Link](https://en.wikipedia.org/wiki/Numerical_control)]

2) GCODE is the language which is used to program a CNC machine. It can most easily be compared to an assembly language, except rather than the instructions moving data to and from registers, the instructions move the axes and tools in order to machine parts. 

3) RS232 25 pin serial port is a standard interface for serial communication that enables the transmission and reception of data between various devices using a serial protocol. Typically only 9 out of the 25 pins were used for communication, so what is colloquially know as an RS232 connector is a port that only has 9 pins. [[Wikipedia Link](https://en.wikipedia.org/wiki/RS-232)]

4) Controller Data Structure
The controller data structure serves as a crucial component in managing the interactions between the model (data) and the view (user interface) within the MVC architecture. It plays a pivotal role in ensuring the seamless flow of information and the effective execution of backend functionalities.


## Project Plan

### 1.1 Issues
1.1.1 Fix Error: FileNotReady when attempting to upload a file on the CNC (Backend) (Bug)
* Description: Users are encountering a "FileNotReady" error during attempts to upload a file on the CNC backend.
* Deadline: 0.3.0

### 1.2 Enhancements
1.2.1 Proposal: Add Advanced Debug Menu
* Description: Proposes the addition of an advanced debug menu to enhance debugging capabilities within the application.
* Deadline: 0.3.0

1.2.2 Create Progress Bar showing Progress of GCODE upload
* Description: Proposes the creation of a progress bar to visually represent the progress of GCODE uploads, enhancing user feedback.
* Deadline: 0.3.0

1.2.3 UI Overhaul
* Description: Proposes a comprehensive overhaul of the user interface (UI) to improve the overall user experience and visual aesthetics.
* Deadline: 0.3.0

1.2.4 Upload backend should warn the user if the input document contains invalid characters
* Description: Proposes the implementation of a warning system to alert users when the input document contains invalid characters.
* Deadline: 0.3.0

1.2.5 Add functionality that converts Unix text encoding to MSDOS
* Description: Proposes the addition of functionality to convert Unix text encoding to MSDOS, enhancing compatibility.
* Deadline: 0.3.0

1.2.6 Create a system to auto-select the most recently used serial port
* Description: Proposes the implementation of a system to automatically select the most recently used serial port, streamlining user interactions.
* Deadline: 0.3.0

1.2.7 Add advanced options in Configuration Menu
* Description: Proposes the addition of advanced options within the Configuration Menu to provide users with more control over settings.
* Deadline: 0.3.0

1.2.8 Write Backend for GCode Download
* Description: Proposes the development of a backend system to facilitate GCode downloads, enhancing the overall functionality of the application.
* Deadline: 0.3.0

<img width="1679" alt="Screenshot 2023-11-12 at 5 55 14 PM" src="https://github.com/VisenDev/Saver5/assets/48253336/34f63ec8-e589-4791-ac07-f25108b4b6d0">

