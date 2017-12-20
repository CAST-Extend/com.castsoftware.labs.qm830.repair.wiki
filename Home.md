Welcome to the com.castsoftware.labs.qm830.repair wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available _by CAST User Community_ and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
The temporary extension overrides AIP 8.3.0 standard description for a couple of new Quality Rules.
The exact list is available below in section **TBC**

# In what situation should you install this extension?
When your JEE or .NET analysis need complete and accurate descriptions, in order to favor CED and AED consumption in development teams. This extension also allows better CISQ and CWE coverage estimation.

It does not affect the analysis results in any mean. It does only change the QRs descriptions.


# CAST AIP compatibility

This extension is **applicable to AIP 8.3.0 only** for the moment.
It does not apply to former AIP releases, since the target QRs were not present.


# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)    | 

# Configuration instructions

Once registered, this extension loads the enhanced descriptions in the Dashboard Service...and MNGT schema's Assessment Model too.        
Since AIP 8.3.0 has a new feature to update MNGTschema at the same time, no **Import Assessment Model** is required any more.

# Operation instructions

none.                
The description will display in CED and AED Dashboards.


# What results can you expect?

Correct (enhanced) descriptions for the following quality rules, contributing to 5 different Technical Criteria as follow:

## List of quality rules - per technical criteria

| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 8152        | Avoid having transaction with the Thread.Sleep method in a loop                               |


| 61018       | Efficiency - Memory, Network and Disk Space Management                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 8154        | Avoid using GC.Collect()                                                                      |


| 66065       | Secure Coding - Time and State                                                                | 
| ------------|:----------------------------------------------------------------------------------------------|
| 8158        | Runtime Resource Management Control Element in a Component Built to Run on Application Servers|


| 66066       | Secure Coding - Encapsulation                                                                 | 
| ------------|:----------------------------------------------------------------------------------------------|
| 8148        | Avoid artifacts having Incorrect Type Conversion or Cast                                      |


| 66069       | Programming Practices - Unexpected Behavior                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 8150        | Avoid using Parse for primitive types, use instead TryParse                                   |
| 8156        | Persistent classes should implement GetHashCode() and Equals()                                |
 


# Known issues

- TBD

# Limitations and potential enhancements

- repair more QR descriptions, from past releases. Focus on critical QR.
- Make sure each QR sharing the same scope (SQL procedure or SetID) have the same scope description
- Make sure QR having an associated value have a specific description for the same (as an alternate name (9), as well as in the Output description (8).

