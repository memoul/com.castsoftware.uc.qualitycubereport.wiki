Welcome to the com.castsoftware.uc.qualitycubereport wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension allow to export the latest quality cube from https://technologies.castsoftware.com Rest API into an Excel report file

<a name="situation"></a>
# In what situation should you install this extension?
When you want to generate an Excel quality cube export of all CAST platform and CAST Product extensions quality rules

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension extract all data from CAST AIP 8.0 onwards
 

<a name="supporteddbms"></a>
# Supported DBMS servers
N/A

<a name="configuration"></a>
# Configuration instructions

Once registered, you need to configure the batch file with your prefered options.

<a name="operation"></a>
# Operation instructions
Requires a Java runtime 8

In the .bat file provided
If  you don't have JAVA_HOME env variable already defined, define the JAVA_HOME    
- Configure below variables :    
   * LOOKUPEXTENSIONS : empty if you want only AIP platform quality rules, or -lookupExtensionsDetails if you want also all Product extension rules
   * LOOKUPQRDETAILS: empty if you want the basic quality rules informations, or -lookupQualityRuleDetails if you want more details (Quality standards only as of 1.0.1 version)
   * AIPVERSION: empty if you want the latest AIP platform version, or version name if you want a particular version, example : 8.2.5_1598

For the extensions, only the last version realeased quality rules are extracted (even if alpha or beta)

<a name="expect"></a>
# What results can you expect?
An excel report containing the quality rules details :    
- Quality rule id
- Quality rule name    
- Platform / Extension containing the quality rule
- Criticality
- URL of the quality rule on https://technologies.castsoftware.com for more details
- List of technologies applicable 
- Technology standards, if option -lookupQualityRuleDetails is enabled

<a name="links"></a>
## Links
N/A
<a name="rules"></a>
## List of quality rules
N/A

<a name="knownIssues"></a>
# Known issues
- none

<a name="limitations"></a>
# Limitations and potential enhancements
- none

<a name="rn"></a>
# Release Notes
## Version 1.0.1
* Initial version published

