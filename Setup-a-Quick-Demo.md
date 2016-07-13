

1. Install the Data Concierge Mashup by unzipping the DataConciergev12.zip file to C:\Program Files\Qlik\Sense\Client on your Sense Server (tested in Server 2.1, 2.2 and 3.0 as of 06/2016)

2. Import the Qlik Sense Application in your Qlik Sense QMC (Qlik Data Concierge V1.2.qvf):

3. Configure the DataConcierge.js file according to the customer's system (URL, App id of Qlik Data Concierge V1.2) 

   **typically, only these two variables at the top of the .js file will have to be modified. The AppID can be derived from the QMC app overview, after including the AppID column to the view.**

   ![](https://raw.githubusercontent.com/QlikPreSalesDACH/Qlik-Data-Qoncierge/master/IMAGES/1.png)

4. Access the Mashup

   Now it should be possible to open the QDC-Mashup in your Browser. To open the QDC type in the URL to the Mashup in the address field of your browser like this:

   `http(s)://<SERVERNAME>/resources/DataConciergev12/DataConcierge.html`


----------
Now the Mashup is accessible and uses the imported Qlik Sense Application to offer the selection dialog. Please keep in mind that you won't get data from an SAP BW system now. This installation is just to demonstrate the Mashup Frontend. 