# Introduction
### Purpose of the system
The purpose of the system we are creating in this project is make an application to easily and reliably perform G-code I/O on CNC Machines1. In order to increase efficiency for a critical processes for our client, Kager Industries.
(Connor: Will add more to this later tonight)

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
_Explain the existing system (if you do not have, skip)._

## Proposed software architecture

### Overview

### Subsystem decomposition

### Hardware/software mapping

### Persistent data management

### Access control and security

### Global software control

### Boundary conditions

## Subsystem services

## Glossary
1. Computer Numerical Control(CNC) Machine is the automated use of computers to control various tools, including drills, lathes, and 3D printers, transforming materials, into specific shapes without manual operator intervention. [[Wikipedia Link](https://en.wikipedia.org/wiki/Numerical_control)]

2. GCODE is the language which is used to program a cnc machine. It can most easily be compared to an assembly language, except rather than the instructions moving data to and from registers, the instructions move the axes and tools in order to machine parts. 

3. RS232 25 pin serial port is a standard interface for serial communication that enables the transmission and reception of data between various devices using a serial protocol.[[Wikipedia Link](https://en.wikipedia.org/wiki/RS-232)] Typically only 9 out of the 25 pins were used for communication, so what is colloquially know as an RS232 connector is a port that only has 9 pins

## Appendix. Project Plan
