Welcome to the com.castsoftware.labs.qm830.repair wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
The temporary extension overrides AIP 8.3.0 standard description for a couple of new Quality Rules.
The exact list is available below in section **TBC**

# In what situation should you install this extension?
When your JEE or .NET analysis need complete and accurate descriptions, in order to favor CED and AED consumption.
It allow also better CISQ and CWE coverage estimation.

It does not affect the analysis results in any mean. It does only affect the QRs descriptions.


# CAST AIP compatibility

This extension is **applicable to AIP 8.3.0 only** for the moment.
It does not apply to former releases, since the target QR where not present.


# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)    | 

# Configuration instructions

Once registered, this extension loads the enhanced descriptions in the Dashboard Service...and MNGT schema too.
Since AIP 8.3.0 has a new feature to update MNGTschema at the same time, no **Import Assessment Model** is required any more.

# Operation instructions

none.                
The description will display in CED and AED Dashboards.


# What results can you expect?

Correct (enhanced) descriptions for the following quality rules, contributing to X different Technical Criteria as follow:

## List of quality rules - per technical criteria

| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2106000     | XQuery: StrongTypingInModuleVariableCheck                                                     |
| 2106002     | XQuery: StrongTypingInFunctionDeclarationCheck                                                |


| 61004       | Architecture - OS and Platform Independence                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2106004     | XQuery: XQueryVersionCheck                                                                    |



# Known issues

- TBD

# Limitations and potential enhancements

- TBD

