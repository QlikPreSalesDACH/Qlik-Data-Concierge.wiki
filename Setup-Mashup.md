

1. Install the Data Concierge Mashup by unzipping the DataConciergev11.zip file to C:\Program Files\Qlik\Sense\Client on your Sense Server (tested in Server 2.1, 2.2 and 3.0 as of 06/2016)


2. Setup your Data Connections to BW within Qlik Sense - follow steps [Setup Custom Connectors](https://github.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/wiki/Setup-Custom-Connectors)

      > please note: Change of connections strings does in fact not require access to QMC as described in the PDF anymore, instead, it can also be done right from the data connections panel (Edit connection ) within the data load editor

      **!!! Don't forget to restart the Qlik Sense Engine Service after copying the folders QvBexConnector and QvSAPConnector to C:\ProgramData\Qlik\Custom Data) !!!**

      * For the BAPI Connector

      * For the Bex Connector


3. Import the 2 Qlik Sense Apps:

   * Qlik Data Concierge Extraction 1.1

   * Qlik Data Concierge 1.1

      Configure the DataConcierge.js file according to the customer's system (URL, App id of Qlik Data Concierge 1.1) 

   **typically, only these two variables at the top of the .js file will have to be modified. The AppID can be derived from the QMC app overview, after including the AppID column to the view.**

   ![](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/master/IMAGES/1.png)

4. Access the Mashup

   Now it should be possible to open the QDC-Mashup in your Browser. To open the QDC type in the URL to the Mashup in the address filed of your browser like this:

   `http(s)://<SERVERNAME>/resources/DataConciergev11/DataConcierge.html`