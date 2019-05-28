## 1 Configuration of RFC Connection

To allow the SAP system to access the Juniper Server you must set up a RFC connection.

* Go to tcode SM59
* Choose HTTP Connections to External Server
* Press create
* Enter the target host (planet 9 server) and your applicable settings in Logon & Security. 
* Do a connection test to verify that you are able to reach the server.
* Save

## Create package
Create a customer package. Here all Juniper-POS related objects will be stored.

* Go to tcode SE80
* Create a package named ZJUNIPER_POS


## 2 Function module 

## 2 Ports in IDoc processing

This step is only applicable if you are using Idocs to send data to Juniper-POS.

* Go to tcode WE21
* Choose ABAP-PI and press creat
* Enter name of port: JUNIPER
* Enter description (optional)
* Enter Function 

