This is a guide for setting up WBBDLD as method for POS-outbound from SAP to Juniper-POS.

## 1 Add Message type WBBDLD to distribution model

* Go to tcode BD64
* Choose distribution model _Juniper-POS_ ([how to set up distribution model](https://github.com/juniper-pos/juniper/wiki/Configure-SAP-Technical#7-create-distribution-profile))
* Press "Add message Type":
> Model view: JUNIPER    
> Sender: "your SAP-system"  
> Receiver: JUNIPER  
> Message type: WBBDLD  

## 2 Create POS Condition Type Group (optional: you can use an existing one)
* Go to SPRO->Sales and Distribution ->POS Interface -> OutBound -> Maintain PS Condition Type GRoup
* Create a type group named ZJP

## 3 Create POS Profile
* Go to SPRO->Sales and Distribution ->POS Interface -> OutBound -> Maintain Profile for POS OutBound
* Create a profile named ZJP

## 4 Create assortment list profile
* Go to SPRO->Logistics - General ->Assortment -> Assortment List -> Maintain Profile for Assortment Lists
* Create a profile named ZJP
* Important parameters:
> AL applic. mode: 3  
> Cond. type group: ZJP  

## 5 Set up partner profile
* Go to tcode WE20
* Expand tree "Partner type KU"
* Choose a store and go to edit mode. 
* Add a entry in outbound parameters: 
> Message type: WBBDLD  
> Receiver port: JUNIPER  
> Output mode: Collect idocs  
> Basic type: WBBDLD06  
> Cancel Proccessing after Syntax Error: Yes  
* Repeat for all stores

## 6 Create handler class for WBBDLD idoc
* Go to tcode SE24
* Create class named ZCL_JUNIPER_WBBDLD_OUTBOUND
* Source code [here](https://github.com/juniper-pos/juniper/blob/master/abap/zcl_juniper_wbbdld_outbound)


## 7 Maintain ZJP_IDOC_SENDER
* Add a new entry in table ZJP_IDOC_SENDER
> MESTYP: WBBDLD  
> RCVPOR: JUNIPER  
> IMPL_CLASS: ZCL_JUNIPER_WBBDLD_OUTBOUND  

## 8 Maintain POS settings for store
* Go to tcode WB02
* Choose tab POS
> POS Outbound profile: ZJP  
> Assort. List Profile: ZJP 
* Save
* Repeat for all stores




