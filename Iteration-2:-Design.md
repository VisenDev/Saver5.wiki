Welcome to the Saver4 wiki!

# Project Title: Saver 4
# Team Name: The Motlmen
# Members: 
- Robert Burnett
- Eduardo Palacios
- Elizabeth Salyards
- Connor Bumann  
# Vision Statement:
The purpose of this project is to create an application to easily and reliably perform Gcode I/O on Citizen Cincom CNC machines. This is a very critical process in a CNC machine shop and all previously tried solutions for our client have suffered reliability issues. We want to create something to do this job in a simple and maintainable way.

# Feature List:
* The application should be as cross platform as possible, most importantly it must work on both Macos and Windows
* The user interface should be very simple and intuitive
* The application should not have any external dependencies, installation should be plug and play. 
* The application should allow for configuration of the serial port settings
* The application should ship with configs for A20, B20, and B12 CNC machines
* The application code should strive to be simple and maintainable - such that future maintenance by devs not connected with initial development is possible
* The application should recognize both Unix and MS DOS text encodings, and convert them as necessary (\r\n vs \n)
* The application should be able to detect when a text file has mixed text encodings and be able to fix said issue
* The application should provide a simple file picker and/or file drop system to select what data to transfer
* The application should provide a system for dealing with multiple versions of the same GCODE (whether to overwrite or copy duplicate files)
* The application should provide an interface for downloading code from the CNC via an rs232 serial port
* The application should provide an interface for uploading code to the CNC via an rs232 serial port
* The application should be operational on a usb enabled windows touchscreen tablet, as that will likely be the target machine
* The application should have functionality which explains different GCODE commands when looking at a GCODE file
* The application should have some sort of basic text editing functionality
* The application should either automatically install, or guide the user thru installing the necessary serial port drivers for the chosen platform

# UML Use Case Diagram:
![XML Use Case drawio](https://github.com/VisenDev/Saver4/assets/48253336/ba62a471-7642-4c35-9ac9-abc240eea8c5)


# Key use-cases:
- You have a GCODE program you wrote on a MACOS machine in the office, you need it to be uploaded to a CNC machine in the shop, this program will accomplish that goal via these steps
  - Put the program in the shared gcode folder (this will be a shared folder between all computers that write GCODE)
  - Get a laptop or tablet connected to the shared folder
  - Boot up the application
  - Plug the `usb-to-rs232` cable into the device and connect it to the machine
  - The port and settings should be automatically configured correctly by default
  - Open a file picker to select the correct file and hit `Upload`
  - GCODE upload should be performed successfully
- You modified a GCODE program while running it on the machine. Now you want to save the program on the machine to the shared GCODE folder
  - Get a laptop or tablet connected to the shared folder
  - Boot up the application
  - Plug the `usb-to-rs232` cable into the device and connect it to the machine
  - The port and settings should be automatically configured correctly by default
  - On the CNC machine, click the `output` button
  - The application should recogize GCODE being output and save the contents
  - The user should be able to choose to save the download GCODE to a specific file
- You have a GCODE program running on one machine, now you need to copy it to another CNC machine
  - Perform the steps as shown above for downloading GCODE, then perform the steps for uploading
- You wrote a program on a MACOS computer that uses `unix` text encoding, now you need to upload it to the machines which recognize `msdos` text encoding
  - The application should detect this and automatically convert text to the correct format
- You wrote a program on a MACOS computer that uses `unix` text encoding, however you copied and pasted from a document containing `msdos` text encoding, so now you have a file with a mixed and garbled text encoding. 
   - The application should automatically detect this and fix it
- You wrote a program that contains some invalid GCODE characters, such as lowercase letters
   - The application should automatically warn you before you upload that file that there are errors
- You just acquired a new piece of hardware that you want to be able to perform GCODE IO with
   - The application should guide you thru the process of installing serial drivers and troubleshooting
- You just downloaded a GCODE program from a machine and you are not sure what a GCODE command does
   - THe application should explain what a chosen GCODE command does

# Sequence Diagrams:

### Upload:
![Upload Sequence Diagram](https://github.com/VisenDev/Saver4/assets/48253336/ad64043f-e1fa-41e3-906c-f1ecb7a7669a)


### Download:
![Download Sequence Diagram drawio](https://github.com/VisenDev/Saver4/assets/48253336/b9bc9630-fbb9-4430-95a8-39ef75767126)


# Architecture:
## Tech Stack
 - Frontend: The frontend will be written in `go` and use `fyne-io/fyne` for UI
 - Backend: The backend will be written in `go` and use the serial port library `go-serial` for GCODE IO. We will also need Serial Device Drivers
 - Database: The application will also use windows shared folders to sync the list of GCODE files (the simplest solution is the best)
 - Operating System: The Application will be cross platform
 - Version Control: `git`

## Picture of Tech Stack
![tech-stack](https://github.com/VisenDev/Saver4/assets/48253336/b7511190-b084-4fc3-a4ff-f176031995ff)


## Architectural design patterns
- The current plan is for our code to approximate a Model-View-Controller architectural design pattern. The user interface will display data from the model, then on user input that will send new data to the controller which can decide how to procede. 

## Proposed Frameworks and Libraries 
- Go GUI `fyne-io/fyne`
- Go serial port communication `bugst/go-serial`
- Go Native File Dialog `sqweek/dialog`
- Go Filepath Expander `mitchellh/go-homedir`

# UML Class diagrams:
Class diagrams for our project won't exactly be typical since Go is not an Object Oriented Language, so we don't really have classes. However we do have structs and methods that will operate on those structs. So that is what we will put here.
![Class Diagram drawio](https://github.com/VisenDev/Saver4/assets/48253336/ab928456-39cb-48d6-a21e-040854ab1bd9)


# Initial Code:

Our initial code is aimed at creating a Minimum Viable Prototype. One of the most complex parts of this project is to figure out how to get the operating system to recognize a usb-to-rs232 cable as a serial port. This depends on the exact version of the OS, the specific cable we are using, etc... So our initial code is focused on providing an interface that will let us test communication between computer and machine in a cross platform way. This will allow us to learn which serial drivers we will need to install, what configuration issues we will have, etc...

The UI generated by our initial code looks like this. 

<img width="799" alt="Screenshot 2023-10-08 at 12 30 12 PM" src="https://github.com/VisenDev/Saver4/assets/48253336/a5aa6334-d3c1-46c7-bae4-608511d62fb9">

This is much simpler than what the final version will, have. But this is some basic functionality implemented.

# Project Timeline:

<img width="1680" alt="Screenshot 2023-10-08 at 8 21 21 AM" src="https://github.com/VisenDev/Saver4/assets/48253336/285b6d13-20f8-458d-b5b6-dcdca8d5a200">
