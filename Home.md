Welcome to the com.castsoftware.labs.train.sdk.ua.batch wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension demonstrate several aspect of the Extension SDK. It is not intended to be deployed in production.    
It is intended to serve as a sample and then a quick start for UA (Universal Analyzer) custom quality rules development.        
Extension SDK official documentation is here : [CAST Extension SDK’s documentation](http://cast-projects.github.io/Extension-SDK/doc/index.html)

<a name="situation"></a>
# In what situation should you install this extension?
It should never be deployed in production.    
OTOH, when you plan to add custom quality rules, you can duplicate this extension, change the extension's id, title and other details, and duplicate the sample quality rule delivered in this template.    
Custom properties IDs as well as metric IDs should be allocated in custom ranges, with prior reservation.

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.1.7
Initial public version, as same level as used in April 2017 training in Bangalore

## Version 2.0.0
Moved to Master Files for the metric tree fragment generation
Bundled with Master File Compiler and its Tutorial as .PDF

## Version 2.1.0 - not published.
Update 2021 for latest Master File compiler and technics.   

## Version 2.2.0
Adding sizing-measure with originalName="Number of Batch program", as sample for Technical Size.       