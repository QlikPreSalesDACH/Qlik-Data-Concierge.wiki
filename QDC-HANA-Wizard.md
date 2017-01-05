    The QDC HANA Wizard usese the following files:
    
    Frontend (webapplication):
    - qdc-hana.html
    - qdc-hana.js
    	
    Backend (metadata):
    - QDC - SAP HANA V1.1.qvf

Setup Data Connection to SAP HANA System
--------------------------------------
To use the QDC HANA Wizard we need to have a working ODBC connection to the SAP HANA system. We recommend to use the current SAP HANA ODBC driver.

**ODBC connection:**

 -  [create an ODBC connection](http://help.qlik.com/en-US/sense/3.1/Subsystems/Hub/Content/DataSource/ODBC.htm) as a SYSTEM-DSN

  
Setup Metadata Extraction
-------------------------

 1. Please navigate to your **Qlik Sense Hub** to open the imported Application (**QDC - SAP HANA V1.1**)

 2. Enter the "**Data Load Editor**" to edit the script.
 
 ![enter image description here](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Data-Concierge/master/IMAGES/21.png)

   The Script contains just the section "**Data Model**". 
   
   Replace the library connection with your connection to SAP HANA in line 1 and run the script.
   
----------


#### Make the Qlik Data Concierge accessible for your users.

To make the Qlik Data Concierge accessible for your users you need to publish the reloaded application to a Stream in Qlik Sense that is accessible for your users.


####**You are now good to go with the Qlik Data Concierge.**