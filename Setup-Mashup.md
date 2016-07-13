

1. Install the Data Concierge Mashup by unzipping the DataConciergev12.zip file to C:\Program Files\Qlik\Sense\Client on your Sense Server (tested in Server 2.1, 2.2 and 3.0 as of 06/2016)

2. Setup your Data Connections to BW within Qlik Sense - follow steps [Setup Custom Connectors](https://github.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/wiki/Setup-Custom-Connectors)

      * For the BAPI Connector

      * For the Bex Connector

      > * Don't forget to restart the Qlik Sense Engine Service after copying the folders QvBexConnector and QvSAPConnector to C:\ProgramData\Qlik\Custom Data.

      > * If you like to establish connections to several (more than 1) SAP BW systems you need to setup Data Connections for each SAP BW system.


3. Import the 2 Qlik Sense Apps:

   * Qlik Data Concierge Extraction 1.1

   * Qlik Data Concierge 1.1

      Configure the DataConcierge.js file according to the customer's system (URL, App id of Qlik Data Concierge 1.1) 

   **typically, only these two variables at the top of the .js file will have to be modified. The AppID can be derived from the QMC app overview, after including the AppID column to the view.**

   ![](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/master/IMAGES/1.png)

4. Access the Mashup

   Now it should be possible to open the QDC-Mashup in your Browser. To open the QDC type in the URL to the Mashup in the address filed of your browser like this:

   `http(s)://<SERVERNAME>/resources/DataConciergev11/DataConcierge.html`