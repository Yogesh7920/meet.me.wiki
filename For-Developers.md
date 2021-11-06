# Development Environment
Before we start writing a line of code, we need to set up our development environment.
Following are the tools and technologies we are using for development.

* **Operating System**: Windows OS is recommended but you can use Linux OS as well. You won't be able to build the complete project if you are using Linux because the project _Client_ requires Windows OS.
* .NET core (We are using c-sharp).
* **IDE**: You can use any IDE of your choice but **Visual Studio** 2019 (or latest) is recommended. 

# Understanding the code structure

This project is divided into `five` different modules. 
1. UX
2. Dashboard
3. Content
4. Screenshare and Whiteboard
5. Networking

Each of the modules has two parts `client-side` and `server-side`. 

You can find the associated folder with each module with the same name as the module name and both client-side and server-side code goes into the same folder (except UX). For UX, we have two different folders `Client` which contains the code related to the client-side of the UX module, and `Server` which contains the code related to the server-side of the UX module. 
Also, for Screenshare and Whiteboard, we have two different folders as `Screenshare` and `Whiteboard`. Other than that we have one folder `Testing` for testing purposes.

The below table listed all the folders and the contents of that folder.
| Folder name   | Content |
|---------------|---------|
| Client        | UX module (client-side)|
| Content       | Content module (both client and server-side)   |
| Dashboard     | Dashboard module (both client and server-side) |
| ModuleSpec    | Specs of all the modules |
| Networking    | Networking module (both client and server-side) |
| Screensharing | Screensharing module (both client and server-side) |
| Server        | UX module (server-side) |
| Testing       | Code for testing |
| Whiteboard    | Whiteboard module (both client and server-side) |