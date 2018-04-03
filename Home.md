# The Prototype of a network controlled Power strip

![Picture of the prototype](https://github.com/hcocos/Prototype_Socket/blob/master/images/Prototype.JPG)

This Repository includes the source code for a prototype of a network controlled Power strip. A detailed plan of the internal wiring of the prototype can be seen here [Plan Prototype](https://github.com/hcocos/Prototype_Socket/blob/master/Plan_Steckdose.pdf).

The Repository is organized as follows:

* **Example_Python** - includes the source code for hardware control 
* **WebApp** - includes the webapplication to control the sockets
* **WebService** - includes the source code for a RESTful webservice
* **images** - includes images of the prototype


### Example_Python

This directory includes example source code in Python that demonstrate the access of the Raspberry Pis GPIO-Ports with the use of the Python library **RPi.GPIO**. The file **KASKADE.py** is a Python source file that starts the prototypes sockets sequentially. **LED_ON.py** is used to control the built in status-LED.

### WebApp

This directory includes the source code of a webapplication using the Python framework **Flask**. It features a website which controls the sockets. The dynamic part of the website is implemented in Python.

The file **start.py** starts the webapplication. The directory `webserver/templates` includes the HTML pages of the webapplication. The directory `webserver/static` includes the static content of the webapplication e.g. style sheets, pictures, etc. The file **resources.py** organizes the access of the HTML pages with the incorporated dynamic Python code. 

### WebService

This directory includes the source code of the RESTful webservice. It is implemented in the programming language Python using the framework **Flask**.

### prototype internal

![Prototype internal](https://github.com/hcocos/Prototype_Socket/blob/master/images/Prototype_Internal.JPG)

In the picture above you can see the following appliances:

* 24 Watt USB-Powersupply for Raspberry Pi and Relay Card
* Button for sequiential operation of sockets 
* GPIO-Ports of Raspberry Pi attached to Input of the  Relay Card 
* Main Switch for System

