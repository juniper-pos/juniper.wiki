## 1 Configuration of RFC Connection

To allow the SAP system to access the Juniper Server you must set up a RFC connection.

* Go to tcode SM59
* Choose HTTP Connections to External Server
* Press create
* Enter the target host (planet 9 server) and your applicable settings in Logon & Security. 
* Do a connection test to verify that you are able to reach the server.
* Save

## 2 Create package
Create a customer package. Here all Juniper-POS related objects will be stored.

* Go to tcode SE80
* Create a package named ZJUNIPER_POS

## Create Idoc handler class 
* Go to tcode SE24
* Create a class named ZCL_JUNIPER_IDOC_TO_REST
* Source code: [here](https://github.com/juniper-pos/juniper/blob/master/abap/zcl_juniper_idoc_to_rest)

## 3 Create a function group
* Go to SE37 
* Create a function group named ZJUNIPER_POS

## 4 Create function module for handling IDOC to Rest API
* Go to SE37 
* Create a function module named Z_JP_SEND_IDOC_VIA_REST (add to function group ZJUNIPER_POS)
* Enter parameter (under "Tables"): I_EDIDC like EDIDC
* Source code:

`FUNCTION Z_JP_SEND_IDOC_VIA_REST .  `  
`*"--------------------------------------------------------------------  `  
`*"*"Local Interface:  `  
`*"  TABLES  `  
`*"      I_EDIDC STRUCTURE  EDIDC  `  
`*"--------------------------------------------------------------------  `  
 `" Process IDOCs  `  
  `NEW zcl_juniper_idoc_to_rest( )->process_idocs( it_edidc = i_edidc[] ).  `  
    
`ENDFUNCTION.  `  


## 2 Function module 

## 2 Ports in IDoc processing

This step is only applicable if you are using Idocs to send data to Juniper-POS.

* Go to tcode WE21
* Choose ABAP-PI and press creat
* Enter name of port: JUNIPER
* Enter description (optional)
* Enter Function 

