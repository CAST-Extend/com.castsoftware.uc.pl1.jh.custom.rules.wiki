Welcome to the com.castsoftware.uc.pl1.jh.custom.rules wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of specific custom quality rules for PL/1 applications.

<a name="situation"></a>
# In what situation should you install this extension?
When your AIX application contains PL/1 programs, and specific syntax for database access has been observed.     
In other cases, this extension has no purpose and should not be deployed.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3 to 8.3.49, and will be also in future versions.
It relies on MAv2.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Perform a normal PL/1 analysis (Product extension) for the PL/1 part.

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
MAv2 will add specific properties to objects, when count of pattern > 0.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:
MAv2 log : sample name `MA_PackPL1_PLI;PLC-20221120-185932.castlog`   
DSS_HISTORY table : snapshot local computation


<a name="expect"></a>
# What results can you expect?
New quality rules will be computed and integrated in the AIP Dashboards.

<a name="rules"></a>
## List of quality rules
The following rules are computed by this extension:   

| 66068       | Efficiency - Expensive Calls in Loops                                                         | 
| ------------|:----------------------------------------------------------------------------------------------|
| 7001000     | PLI-JH: Avoid accessing the database within loops - DBREAD                                    |
| 7001002     | PLI-JH: Avoid accessing the database within loops - FILEREAD-SET1                             |
| 7001004     | PLI-JH: Avoid accessing the database within loops - FILEREAD-SET2                             |

| 61018       | Efficiency - Memory, Network and Disk Space Management                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 7001006     | PLI-JH: Identify function candidates (procedure with OUT parameter only)                      |
| 7001008     | PLI-JH: Identify function candidates (procedure with IN-OUT parameter)                        |

| 61008       | Documentation - Automated Documentation                                                       | 
| ------------|:----------------------------------------------------------------------------------------------|
| 7001010     | PLI-JH: Comment Style: Check that all parameters are properly documented                      |
| 7001012     | PLI-JH: Comment Style: Check that beginning and end of comment section are on an empty line   |
| 7001014     | PLI-JH: Comment Style: PASS section should be before RETURN section                           |
| 7001016     | PLI-JH: Comment Style: Check standard for PASS and RETURN sections                            |

<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- properties set by MAv2 : EMBEDDED END tag stops at the first occurence of END pattern found after the VALUE pattern   
- properties set by MAv2 : bookmark at the artifacts level, not at the line level      
- move to SDK-based extension would be a plus, especially for violation bookmarks : could set primary and secondary bookmarks. However it requires to parse the code line by line...     

<a name="RNs"></a>
# Release Notes

## Version 1.0.0 Release Notes  
* Initial release, with first rule        
* Developed and tested on AIP v8.3.47 

## Version 1.0.1 Release Notes
* Internal release  
  
## Version 1.0.2 Release Notes    
* Internal release

## Version 1.0.3 Release Notes  
* First rule modified to include PLC artifacts  ==> Still KO   
* InstallScripts enhanced to get the Assessmen Model refreshed out-of-the-box  ==> Works fine   

## Version 1.0.4 Release Notes  
* Fixed the file PL1CUSTCastMetrics.xml  ==> But still no hit for METRIC Name="Number of Database access inside loops - DBREAD" ==> rule KO

## Version 1.0.5 Release Notes  
* Fixed the regexp for END of EMBEDDED metric inside the file PL1CUSTCastMetrics.xml   

## Version 1.0.6 Release Notes  
* Fixed issue in Metric Tree : wrong total procedure (was correct in Master Files, but not in AdgConfigData XML file)

## Version 1.0.7 Release Notes  
* Fixed the associated value in metric tree: now integer, to report the number of violation occurences in the artifact in violation   

## Version 1.1.1 Release Notes
* Two more rules, to increase the coverage of database and file access inside loops   
* Tested OK for the 3 rules   

## Version 1.2.0 Release Notes
* 6 more rules, dedicated to comment block checks
* Tested KO for the scope.

## Version 1.2.5 Release Notes
* First 1.2.x validated release