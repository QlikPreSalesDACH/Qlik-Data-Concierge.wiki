

1. Install the Data Concierge Mashup by unzipping the DataConciergev12.zip file to C:\Program Files\Qlik\Sense\Client on your Sense Server (tested in Server 2.1, 2.2 and 3.0 as of 06/2016)

2. Setup your Data Connections to BW within Qlik Sense - follow steps [Setup Custom Connectors](https://github.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/wiki/Setup-Custom-Connectors)

      * For the BAPI Connector

      * For the BEx Connector
         * **Using Qlik SAP Connector smaller than 6.3.0:**
      Setup your BEx Connections as described in the following steps [Setup Custom Connectors](https://github.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/wiki/Setup-Custom-Connectors)
        
         * **Using Qlik SAP Connector 6.3.0 :**
            Version 6.3.0 delivers a native Qlik Sense BEx Connector. If you like to use the native Qlik Sense BEx Connector you will find some information for configuration here:
               * [Qlik Connector for use with SAP Netweaver 6.3](http://help.qlik.com/en-US/connectors/Subsystems/SAP_SQL_Connector_help/Content/6.3/ReleaseInfo/QlikSense-6.3.htm)
               * [Create an SAP BEx connection](http://help.qlik.com/en-US/connectors/Subsystems/SAP_SQL_Connector_help/Content/6.3/QS-connection/SAP-BEx-create-connection.htm)
          

   > * Don't forget to restart the Qlik Sense Engine Service after copying the folders QvBexConnector and QvSAPConnector to C:\ProgramData\Qlik\Custom Data.
   > * If you like to establish connections to several (more than 1) SAP BW systems you need to setup Data Connections for each SAP BW system.


3. Import the Qlik Sense Application in your Qlik Sense QMC (Qlik Data Concierge V1.2.qvf):

4. Configure the DataConcierge.js file according to the customer's system (URL, App id of Qlik Data Concierge V1.2) 

   **typically, only these two variables at the top of the .js file will have to be modified. The AppID can be derived from the QMC app overview, after including the AppID column to the view.**

   ![](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/master/IMAGES/1.png)

5. Access the Mashup

   Now it should be possible to open the QDC-Mashup in your Browser. To open the QDC type in the URL to the Mashup in the address field of your browser like this:

   `http(s)://<SERVERNAME>/resources/DataConciergev12/DataConcierge.html`


----------
Now the Mashup is accessible and uses the imported Qlik Sense Application to offer the selection dialog. Please go the the next installation section to setup the Meta-data extraction from your SAP BW system(s).

[Jump to  "Setup Metadata Extraction"](https://github.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/wiki/Setup-Metadata-Extraction)