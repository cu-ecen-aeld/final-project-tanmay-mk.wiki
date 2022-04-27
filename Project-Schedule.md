# Overview
Our goal is to create a working prototype of a Smart Classroom which mainly employs two different applications: first, a facial recognition system which will be used to mark the attendance of the students; secondly, a temperature sensor which will take input from outside of the classroom (environment/surrounding) and set the classroom temperature accordingly. For example, if the surrounding temperature is 90 F, then the classroom temperature should be cooler, to avoid perspiration. Conversely, if the temperature outside the classroom is 40 F, then the temperature of the classroom should be a bit higher, to avoid shivering. The server will mark the attendance as well as monitor the surrounding temperature and send the recorded data to the client using TCP/IP socket communication. The client will then display the received data on a LCD display. Furthermore, the server will also send the recorded data to a Bluetooth application using BlueZ stack on Raspberry Pi. 
## Goals
* Implement face recognition using custom Linux systems and OpenCV libraries.
* Implementing I2C driver for Temperature sensor using Buildroot on RPI Server.
* Implementing GPIO driver for LCD Display using yocto (fallback: Buildroot) on RPI Client.
* Established Client-Server communication using socket implementation to share data.
* Implementing a Bluetooth LE server that sends the measured data to the Bluetooth client (App)

## Motivation
* To understand and implement the Computer Vision applications of Embedded Systems.
* To understand and implement I2C communication protocol & GPIO device driver to interface sensors to a microcontroller. 
* Learn more about Yocto and Buildroot platforms introduced in ECEN 5713 Advanced Embedded Software Development class. 
* Learn more about Bluetooth stack and implement a simple Bluetooth LE application.
* Learn more about multithreading systems and implement a system with multiple tasks which can occur simultaneously using POSIX API’s. 

## Block Diagram
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-Amey2904dash/blob/main/wiki_images/Block%20Diagram.png)

# Target Build System
We will be using Buildroot on both server & client side.
## Stretched Goal
We will try to implement Yocto on the client side if the basic implementation of the project is complete.

# Hardware Platform
* Two Raspberry Pi 3 B+ board.
* Temperature sensor : TMP102
* Logitech C200 Camera
* 16x2 LCD Display
* Monitor Display

# Open Source Projects Used
[OpenCV](https://docs.opencv.org/4.x/) (Open Source Computer Vision Library)

# Previously Discussed Content
* Buildroot implemented in Assignment-4
* aesdsocket implemented in assignment-5

# New Content
* Socket communication between both Raspberry Pi boards
* I2C Driver
* GPIO driver
* Bluetooth communication between server RPi and a Bluetooth client (mobile App)
* Camera Interfacing using OpenCV
* Implementing Buildroot on Raspberry Pi board.

# Shared Material
N/A

# Source Code Organization
* Buildroot Repository for client will be hosted at [Tanmay's Repository](https://github.com/cu-ecen-aeld/final-project-tanmay-mk)
* Buildroot Repository for server will be hosted at [Varun's Repository](https://github.com/cu-ecen-aeld/final-project-varun2506.git)
* Application Source Code will be hosted at [Amey's Repository](https://github.com/cu-ecen-aeld/final-project-Amey2904dash.git)

# Group Overview
## Team project members:
* Tanmay Kothale ( Role: Embedded Firmware Engineer )
  * Server Buildroot bringup on RaspberryPi
  * Camera interfacing with OpenCV for facial recognition basic implementation
  * Final implementation for facial recognition system using predefined database
  * Final integration and testing

* Varun Mehta ( Role: Embedded Firmware Engineer )
  * Client Buildroot bringup on RaspberryPi
  * I2C Driver implementation for temperature sensor on Server Side
  * BlueZ stack implementation
  * Final integration and testing

* Amey Dashaputre ( Role: Embedded Firmware Engineer )
  * Socket communication between client and server
  * GPIO Driver implementation for LCD display on Client Side
  * Implementation of multithreading for task execution
  * Final integration and testing

# Schedule Page
Click [here](https://github.com/cu-ecen-aeld/final-project-Amey2904dash/wiki/Final-Project-Schedule-Page) to refer the Project Schedule page.