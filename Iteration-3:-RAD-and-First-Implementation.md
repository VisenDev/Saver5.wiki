# Requirements Analysis Document (RAD)
## Introduction
**Project Title:** Saver4 <br/>
**Team Name:** The Motlmen <br/>
**Members:**
   * Robert Burnett
   * Eduardo Palacios
   * Elizabeth Salyards
   * Connor Bumann

### Purpose of the system
The purpose of the system we are creating in this project is make an application to easily and reliably perform G-code I/O on CNC Machines<sup>1</sup>. In order to increase efficiency for a critical processes for our customer, Citizen Cincoms. 
**(Look over this)**

### Scope of the system
The system's scope encompasses a cross-platform application for macOS and Windows with an intuitive interface, devoid of external dependencies for easy installation. It should configure serial ports, include CNC machine presets, and focus on code simplicity and maintainability. The application will manage text encodings, file selection, and GCODE versions, offering interfaces for RS232 serial port<sup>2</sup> communication. 
**(Look over this)**

### Objectives and success criteria of the project


### Definitions, acronyms, and abbreviations

* GCODE - A language structured as a list of procedural commands that is used to control a CNC machine.

* CNC Machine - Computer Numerical Control Machine (More info in Glossary)

* Serial Ports - a hardware connection for sending and receiving data between devices.

* MacOS - More formally known as OSX, MacOS is an operating system developed and marketed by Apple Inc. since 2001. It is the primary operating system for Apple's Mac computers.

### References

### Overview

## Current system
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


## Proposed system
(Eduardo)

### Overview

### Functional requirements
(Eduardo)

## Non functional requirements
(Elizabeth)

### Usability
The application is designed to be used by anyone operating a CNC machine. The interface is simple so little to no technical background is required.

### Reliability
The application is designed to need little to no IT troubleshooting. There is a “Help” section in the interface for any user instructions. 

### Performance
With GoLang, the speed of the application will be slower than using a language such as C++ or C. However, GoLang is compiled so it is faster than Python and will allow for less powerful machines to run the application.

### Supportability
The application is designed to be plug and play with no outside resources accessed. Everything needed is downloaded.

### Implementation
The finished application uses GoLang’s compiler to create a single executable file. The file is downloaded onto a computer and ran when needed. 

### Interface

### Packaging
The application is distributed as a single executable file.

### Legal
Everything the application uses is open sourced. 

## System models
(Elizabeth)

### Scenarios

### Use case model 
**(THIS IS THE USE CASE DIAGRAM FROM ITERATION 2 IMPROVE AS NEEDED)**
![XML Use Case drawio](https://github.com/VisenDev/Saver4/assets/48253336/ba62a471-7642-4c35-9ac9-abc240eea8c5)

### Object model

### Dynamic model
Upload:<br/>
![Upload Sequence Diagram](https://github.com/VisenDev/Saver4/assets/48253336/ad64043f-e1fa-41e3-906c-f1ecb7a7669a)


Download:<br/>
![Download Sequence Diagram drawio](https://github.com/VisenDev/Saver4/assets/48253336/b9bc9630-fbb9-4430-95a8-39ef75767126)

### User interface (navigational paths and screen mock-ups)

## Glossary

1. Computer Numerical Control(CNC) Machine is the automated use of computers to control various tools, including drills, lathes, and 3D printers, transforming materials, into specific shapes without manual operator intervention. [[Wikipedia Link](https://en.wikipedia.org/wiki/Numerical_control)]

2. RS232 25 pin serial port is a standard interface for serial communication that enables the transmission and reception of data between various devices using a serial protocol.[[Wikipedia Link](https://en.wikipedia.org/wiki/RS-232)] Typically only 9 out of the 25 pins were used for communication, so what is colloquially know as an RS232 connector is a port that only has 9 pins


## Group Contributions Log - Week of Iteration 3
(Will be updated before submission)

### Eduardo 
- Commits made to the repo: 0
- Issues created: 0
- Issues fixed: 0
- Meetings skipped: 1
- Wiki page edits: 0

### Elizabeth
- Commits made to the repo: 0
- Issues created: 0
- Issues fixed: 0
- Meetings skipped: 0
- Wiki page edits: 0

### Connor
- Commits made to the repo: 0
- Issues created: 0
- Issues fixed: 0
- Meetings skipped: 0
- Wiki page edits: 2

### Robert
- Commits made to the repo: 5
- Issues created: 4
- Issues fixed: 2
- Meetings skipped: 0
- Wiki page edits: 8
