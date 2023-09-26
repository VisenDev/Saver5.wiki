Welcome to the Saver4 wiki!

# Project Title: Saver 4
# Team Name: The Motlmen
# Members: 
- Robert Burnett
- Eduardo Palacios
- Elizabeth Salyards
- Connor Bumann  
# Vision Statement
The purpose of this project is to create an application to easily and reliable perform Gcode I/O on Citizen Cincom CNC machines
# Feature List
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
# UML Use Case Diagram 
![Use_Case_Diagram drawio-1](https://github.com/VisenDev/Saver4/assets/145035441/4135c539-f066-4f8d-bdfd-2e58b00f4d96=250x250)
[Use_Case_Diagram.drawio.pdf](https://github.com/VisenDev/Saver4/files/12732035/Use_Case_Diagram.drawio.pdf)

# UI Sketch
![UISketch-1](https://github.com/VisenDev/Saver4/assets/145035441/1b5a1781-ab9a-42c1-b137-7ad87b08e688=250x250)
[UISketch.pdf]
(https://github.com/VisenDev/Saver4/files/12732039/UISketch.pdf)
# Key use-cases 

- Being able to detect when the text encoding of a text file is incorrect or mixed and still upload the file correctly. This is a key use case of this application because the differences between windows and unix newlines have caused major issues for the previous iterations of the `Saver` Program
# Architecture: 
 - The current plan is to use Golang as our development language for several reasons
   - Cross Platform
   - Easy Cross Compilation
   - Built in package manager and build system (eg, eliminate the dependencies on complex makefiles and/or cmake)
   - Simple statically typed syntax
 - As for libraries, we intend to use the `fyne` UI library for our graphical user interface, and `go-serial` for our serial port backend