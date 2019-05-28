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



