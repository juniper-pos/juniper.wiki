## 1 Configuration of RFC Connection

To allow the SAP system to access the Juniper Server you must set up a RFC connection.

* Go to tcode SM59
* Choose HTTP Connections to External Server
* Press create
* Enter the target host (planet 9 server) and your applicable settings in Logon & Security. 
* Do a connection test to verify that you are able to reach the server.
* Save

## 2 Create a development package
* Go to tcode SE80
* Create package ZJUNIPER_POS

## 3 Create/Import Z-development objects
Import the all the contents of NUGG_JUNIPER-POS.nugg. You can find it [here](https://github.com/juniper-pos/juniper/tree/master/abap). This contains all ABAP development needed to connect to Juniper POS using WBBDLD. Feel free to modify the source code to match your needs.  

For instructions on how to import .NUGG files into your SAP-system, go [here](https://wiki.scn.sap.com/wiki/display/ABAP/SAPlink).  
Also install  plugins for SAPLINK from [here](https://app.assembla.com/spaces/saplink-plugins/subversion/source/HEAD/build) so you are able to import all objects. 



## 4 Ports in IDoc processing

* Go to tcode WE21
* Choose ABAP-PI and press create
* Enter name of port: JUNIPER
* Enter description (optional)
* Enter Function module Z_JP_SEND_IDOC_VIA_REST

## 5 Create logical system
* Go to BD54
* Create a new entry:
> Logical system: JUNIPER  
> Name: Juniper-POS

## 6 Create Distribution profile
* Go to tcode BD64 
* Edit mode
* Create model view:
> Short text: Juniper-POS  
> Technical name: JUNIPER


 


