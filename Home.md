# Welcome to the Qlik Data Qoncierge wiki!

## How do I set it up?:


## Requirement:
**General**
* Qlik Sense 2.2 Enterprise

**Backend (Metadata extraction)**
* Qlik Connector for SAP 6.1.2 (Prepare access for BAPI and BEx Connector)

**Frontend (Mashup)**
* refer to [Qlik Sense System Clients Requirements](http://help.qlik.com/en-US/sense/2.2/Subsystems/Installation/Content/Introduction/system-requirements.htm)


## Current limitations and known issues:
**Hierarchies**
* if a Variable refers to a Hierarchy and is a mandatory field, we currently cannot support this.

**Browser Versions**
* please use the latest versions for your Browser of choice. We detected some issues with Firefox 44.1.

**Metadata extraction - load time**
* if you want to extract Metadata from "larger" BW system, please keep in mind that the extraction process might take several hours.
* extraction process examples
   * our internal B7Q system: 53 Querys, round about 5 minutes
   * our interal B7T system: 1.760 Querys, round about 4 hours
* of course you can always limit the number of Querys as described above

**Member/Master data extraction**
* the Metadata extraction process extract all Master data which is related to your selected Querys
* within a customer environment you might see huge amounts of data in the area of Master data (e.g. customers, materials, etc.). In some cases there might be millions of rows that have to be extracted within a production scenario.
* the total number of members can be defined by using the script variable v_VariableMemberLimit, which is set to 1.000 members by default if you don't declare something different during the extraction process

**BW Querys**
* if the name of a measure consists of a variable, the target fieldname will include the variable name and not the content of it. This is a limitation of the SAP connector itself.
   * e.g. Load [DQXNMTOVQ2H9B89J253MCBHHL] AS [&ZVT_EXRATE_M& : debts at &ZVBSA_CLEARDATE&] … FROM…
* sometimes the name of a measure/dimensions includes a carriage return within the Query defintion. This will be passed to the load script and might cause some issues

