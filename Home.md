### The Prototype of a network controlled Power strip

![Picture of the prototype](https://github.com/hcocos/Prototype_Socket/blob/master/images/Prototype.JPG)

This Repository includes the source code for a prototype of a network controlled Power strip. 
The Repository is organized as follows:

* **Example_Python** - includes the source code for hardware control 
* **WebApp** - includes the webapplication to control the sockets
* **WebService** - includes the source code for a RESTful webservice
* **images** - includes images of the prototype


# Example_Python

This directory includes example source code in Python that demonstrate the access of the Raspberry Pis GPIO-Ports with the use of the Python library **RPi.GPIO**. The file **KASKADE.py** is a Python source file that starts the prototypes sockets sequentially. **LED_ON.py** is used to control the built in status-LED.

### WebApp