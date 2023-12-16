# Requirements Analysis Document (RAD)
# Introduction
**Project Title:** Saver5 <br/>
**Team Name:** The Motlmen <br/>
**Members:**
   * Robert Burnett
   * Eduardo Palacios
   * Elizabeth Salyards
   * Connor Bumann

### Purpose of the system
The purpose of the system we are creating in this project is make an application to easily and reliably perform G-code I/O on CNC Machines<sup>1</sup>. In order to increase efficiency for a critical processes for our client, Kager Industries. 

### Scope of the system
The system's scope encompasses a cross-platform application for macOS and Windows with an intuitive interface, devoid of external dependencies for easy installation. It should configure serial ports, include CNC machine presets, and focus on code simplicity and maintainability. The application will manage text encodings, file selection, and GCODE versions, offering interfaces for RS232 serial port<sup>2</sup> communication. 

### Objectives and success criteria of the project
Create a system to replace the old Saver3 program. The new program must be simple, functional, and cross platform. It should also be very easy to install on new systems with minimal setup. 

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
The application is to be used to transfer files between a shared drive and a CNC machine via serial ports. The application allows files from a shared drive to be uploaded to a CNC machine through serial ports configured in the application. The application can also take GCODE from the CNC machine and download it as a file to be put in the shared drive. The application will be written in golang and have a graphical user interface

# Current system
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


# Proposed system

### Overview
This system allows users to seamlessly navigate and manage files across their PC and CNC machines. The user-friendly interface makes it accessible to individuals with varying technical backgrounds, ensuring smooth adoption.
Users can effortlessly browse directories on their PC, selecting specific files to upload or download. Similarly, the system facilitates searching and transferring of G-code files on the CNC Machine. This bidirectional file transfer capability enhances flexibility.

Key non-functional requirements have been meticulously considered. Usability is prioritized, backed by a simple interface and an integrated help menu for troubleshooting. Reliability is ensured by minimizing IT troubleshooting and offering cross-platform compatibility. Performance is optimized through the use of Go, a compiled language, promising efficiency even on less powerful hardware.

## Functional requirements
- The application should allow for configuration of the serial port settings
- The application should ship with configs for A20, B20, and B12 CNC machines
- The application should recognize both Unix and MS DOS text encodings, and convert them as necessary (\r\n vs \n)
- The application should be able to detect when a text file has mixed text encodings and be able to fix said issue
- The application should provide a simple file picker and/or file drop system to select what data to transfer
- The application should provide a system for dealing with multiple versions of the same GCODE (whether to overwrite or copy duplicate files)
- The application should provide an interface for downloading code from the CNC via an rs232 serial port
- The application should provide an interface for uploading code to the CNC via an rs232 serial port
- The application should have functionality which explains different GCODE commands when looking at a GCODE file
- The application should have some sort of basic text editing functionality
- The application should either automatically install, or guide the user thru installing the necessary serial port drivers for the chosen platform
- The application should warn the user if the input GCODE file has any obvious syntax errors


# Non functional requirements

### Usability
The application is designed to be used by anyone operating a CNC machine. The interface is simple so little to no technical background is required. This will also help ease in the adoption of this program as opposed to older alternatives. 

Additionally, to help with the usability of the application, we are implementing an integrated help menu which should help users debug common issues.

### Reliability
The application is designed to need little to no IT troubleshooting. There is a “Help” section in the interface for any user instructions. 

It also should be much more reliable than the previous program because it is cross platform and isn't entirely reliant on compatibility with a single computer. If one computer goes down, the program can just be booted up on another

### Performance
For its simplicity, Go is a very fast language. So our application should be more than fast enough for its design purposes. It should also be able to run on cheaper hardware since not as much processing power is required.

The reason the application should be fairly quick is that we are using a compiled language, rather than an interpreted one. Code is transformed into native machine code which will run much faster than any interpreted language. 

### Supportability
The application is designed to be plug and play with no outside resources accessed. Everything needed is downloaded. Additionally, great care will be taken to make sure that the application's code base is maintainable, so future support by third party engineers is possible and cost efficient.

### Implementation
The application will be written in golang, which will allow us to compile the project into a single binary file with no external dependencies.  The graphical UI will be create with the `fyne` golang graphics library.

### Interface
The interface to the application will be a graphical user interface created using the `fyne.io` Go gui library

### Packaging
The application is distributed as a single executable file.

### Legal
The codebase of the application is open source. Further collaboration with the Company will help us determine which exact license we should apply. 

# System models

### Scenarios
Upload to CNC:

A user wants to upload a file to a CNC machine. The user logs into a computer and opens the Saver5 application. The user sets the serial port configurations. They select the upload tab on the GUI. They then access the shared drive and select the file they want and download it to the application. The application then sends the file to the serial port. The serial port uploads the GCODE to the CNC machine.

Download to CNC:

A user wants to download a file from a CNC machine. The user logs into a computer and opens the Saver5 application. The user sets the serial port configurations. They select the download tab on the GUI. The application downloads GCODE from the CNC machine. The user then uploads the file to the shared drive.


### Use case model 

![UseCaseV4 drawio](https://github.com/VisenDev/Saver5/assets/48253336/017adc65-4273-4601-acbd-af377834d898)


### Object model

![Services](https://github.com/VisenDev/Saver5/assets/145306613/3b8a049d-6348-4749-b6d2-fb2a4eb14781)

### Dynamic model
Upload:

<img width="946" alt="Screenshot 2023-10-20 at 10 56 09 AM" src="https://github.com/VisenDev/Saver5/assets/48253336/3b77d7cc-31d6-4267-868d-5126e6c24773">

Download:

<img width="1018" alt="Screenshot 2023-10-20 at 10 56 24 AM" src="https://github.com/VisenDev/Saver5/assets/48253336/4cf93259-45de-47a7-9780-a21af0d6bc80">


### User Interface
**Explanation of the user interface:**
In response to the comments requesting a main menu, here is an explanation of our current UI design.

The GUI library we are using has a very easy way to create a list of modern and responsive application tabs. We believe that for the moment this will be the best way to allow users to swap between different parts of the application. Instead of having a main menu and different screens that can be accessed from that main menu, the application has a tab for each screen. The users can very easily click between the different screens which makes the need for a main menu redundant.

This also simplifies the interface and makes the application easier to use, which is one of our design goals for this project. The tab menu is visible in the sidebar in our UI images.

When the application starts up, the default open tab will be the help menu in order to aid any new users in the usage and troubleshooting of the application. (We may also decide to implement another "startup" menu on application open, or a popup accomplishing the same thing").

<br/>

Home Screen:

<img width="805" alt="Home" src="https://github.com/VisenDev/Saver5/assets/145306613/10fb58e9-2408-4f63-ace6-dcdd18a5d77e">

<br/>

Help Screen:

<img width="809" alt="Help" src="https://github.com/VisenDev/Saver5/assets/145306613/629b9c0c-a567-44ed-8427-e79e8db71668">

<br/>

Download Screen: 

<img width="804" alt="Download" src="https://github.com/VisenDev/Saver5/assets/145306613/f4a7f424-a62b-473a-93da-b419df6d3a42">

<br/>

Upload Screen:

<img width="799" alt="Upload" src="https://github.com/VisenDev/Saver5/assets/145306613/3675203c-ee91-4a50-b3ab-ad3de55fde09">

<br/>

Config Screen:

<img width="807" alt="SPCon" src="https://github.com/VisenDev/Saver5/assets/145306613/fdb07cfc-07f6-49c9-8f8e-278a8fe541f7">

<br/>

Error message popup example:

<img width="227" alt="Screenshot 2023-11-01 at 9 51 49 PM" src="https://github.com/VisenDev/Saver5/assets/48253336/2c44ac3c-8dc3-4858-be51-2602fae124e9">


# Glossary

1. Computer Numerical Control(CNC) Machine is the automated use of computers to control various tools, including drills, lathes, and 3D printers, transforming materials, into specific shapes without manual operator intervention. [[Wikipedia Link](https://en.wikipedia.org/wiki/Numerical_control)]

2. GCODE is the language which is used to program a cnc machine. It can most easily be compared to an assembly language, except rather than the instructions moving data to and from registers, the instructions move the axes and tools in order to machine parts. 

3. RS232 25 pin serial port is a standard interface for serial communication that enables the transmission and reception of data between various devices using a serial protocol.[[Wikipedia Link](https://en.wikipedia.org/wiki/RS-232)] Typically only 9 out of the 25 pins were used for communication, so what is colloquially know as an RS232 connector is a port that only has 9 pins

# First Implementation Details

### Summary of Code
Our current code base consists of 261 lines of Go code split across 7 files. 

**Here is a breakdown of each file and what it accomplishes**
- [`main.go`](https://github.com/VisenDev/Saver5/blob/main/main.go) This is the entry point for the program. The model data structure is initialized here and the functions which create the UI are called here
- [`model.go`](https://github.com/VisenDev/Saver5/blob/main/model.go`) This creates the model which stores the programs internal data. It also provides the functions for the upload and download of gcode, etc
- [`help.go`](https://github.com/VisenDev/Saver5/blob/main/help.go) This creates the user interface for the help menu
- [`upload.go`](https://github.com/VisenDev/Saver5/blob/main/upload.go) This creates the user interface for the upload menu
- [`download.go`](https://github.com/VisenDev/Saver5/blob/main/download.go) This creates the user interface for the download menu
- [`config.go`](https://github.com/VisenDev/Saver5/blob/main/config.go) This creates the user interface for the serial config menu
- [`errors.go`](https://github.com/VisenDev/Saver5/blob/main/errors.go) This provides functions to display errors to the end user

### Code Systems and Subsystems
**Data Types Defined**
- `model.go`
```go
// this struct stores the configuration details that will be passed to the upload/download backend
type SerialConfig struct {
	Port     string
	Settings serial.Mode
}

// The model of MVC, stores internal state
type Model struct {
	Config           SerialConfig
	UploadFilepath   string
	DownloadFilepath string
}
```
**Functions defined**
- `main.go`
```go
//program entry point
func main() {...}
```

- `model.go`
```go
// sets the upload filepath for the model
func (self *Model) SetUploadFilepath(path string) error {...}

// reads the value of the upload filepath
func (self *Model) ReadUploadFile() (string, error) {...}

// initializes Model with proper defaults
func DefaultModel() Model {...}

//uploads the file in the model to the port in the model
func (m *Model) Upload() (int, error) {...}
```

- `help.go`
```go
// this function returns the UI for the help menu
func HelpMenu() fyne.CanvasObject {...}
```

- `upload.go`
```go
// this function returns the UI for the upload menu
func UploadMenu(model *Model, w *fyne.Window) fyne.CanvasObject {...}
```

- `download.go`
```go
//this function creates the UI for the download menu
func DownloadMenu(model *Model, w *fyne.Window) fyne.CanvasObject {...}
```

- `config.go`
```go
// this function creates a widget allowing you to select a port
func SerialSelectionMenu(m *Model) fyne.CanvasObject {...}

// this function returns the UI for the configuration menu
func CreateSerialSelection(m *Model) fyne.CanvasObject {...}
```

- `errors.go`
```go
//displays an error to the user
func DisplayError(w *fyne.Window, err string) {...}
```

### Codebase Naming Conventions
- Public functions should be `PascalCase`
- Private functions should be `camelCase`
- Public struct fields should be `PascalCase`
- Private struct fields should be `camelCase`
- Variables should be `snake_case`

### Libraries Used
- Go GUI `fyne-io/fyne`
- Go serial port communication `bugst/go-serial`
- Go Native File Dialog `gen2brain/dlgs`
- Go Filepath Expander `mitchellh/go-homedir`