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
> **Iteration 1 version is present improve as needed for iteration 2**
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

# UML Use Case Diagram:
> **Iteration 1 version is present improve as needed for iteration 2**

![](https://github.com/VisenDev/Saver4/blob/main/docs/use-case.png)
[Use_Case_Diagram.drawio.pdf](https://github.com/VisenDev/Saver4/files/12732035/Use_Case_Diagram.drawio.pdf)

# Key use-cases:
> **Iteration 1 version is present improve as needed for iteration 2**
- Being able to detect when the text encoding of a text file is incorrect or mixed and still upload the file correctly. This is a key use case of this application because the differences between windows and unix newlines have caused major issues for the previous iterations of the `Saver` Program
- Providing an updated interface for GCODE IO with a modern UI that runs on a modern computer. The previous version of this program was last edited in 2004, only runs on windows XP, and has no GUI.
- Providing an easy way to manage GCODE program state. Previously, there would be several copies of every GCODE program. The latest version running on the CNC machine, the version on the Windows XP laptop used to upload and download programs, the version on the usb drive used to transfer programs between office computers and the laptop, and the original version that was written on the project computer. One of the main core uses of this new program interface will be allowing that complexity to be simplified. This new program will allow us to use a standard Windows shared folder to keep files synced between any computers that GCODE on them. Then when downloading from the CNC machine, the `Saver4` program will provide an interface to determine whether to replace any previous version of the GCODE stored in the shared folder, or whether to copy/backup files. 
- Reducing reliance on old outdated hardware and on third party paid solutions

# Sequence Diagrams:

tbd

# Architecture:
> **Iteration 1 version is present improve as needed for iteration 2**
 - The current plan is to use Golang as our development language for several reasons
   - Cross Platform
   - Easy Cross Compilation
   - Built in package manager and build system (eg, eliminate the dependencies on complex makefiles and/or cmake)
   - Simple statically typed syntax
 - As for libraries, we intend to use the `fyne` UI library for our graphical user interface, and `go-serial` for our serial port backend

# UML Class diagrams:

tbd

# Initial Code:

tbd

# Project Timeline:

tbd