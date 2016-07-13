 1. Please navigate to your **Qlik Sense Hub** to open the imported Application (**Qlik Data Concierge V1.2**)

 2. Enter the "**Data Load Editor**" to edit the script.

   The Script contains 2 different sections. Each section has it's own purpose.
    * **Extract Metadata**:
	    * Within this section the Metadata from every configured SAP BW system will be collected.
 process

   * **Load Metadata**:
	   * The Load Metadata section uses the extracted Metadata to load the Query-definition and all of their related Metadata (Dimensions, Measures, Variables etc.)



         > The 1st section is necessary for the first run or if you like to enable new BEx Query's in the Qlik Data Concierge dialog. You need to run the 2nd section to get all of the Metadata details you have configured within the first section.

         > Please keep in mind that you need to comment or uncomment the necessary section to use the functionality. 

   **Please refer to the comments within the Data Load Script section to configure your Metadata-Extraction**

 3. To save the Metadata Extraction results and to reuse them within the 2nd section you need to define a Library to store the results (qvd files) in a Folderconnection.
* Define a Folderconnection 
* set variable **v_QVDs** to the created Folderconnection

 4.  