# GSoC 2016 WebGrass

|Title | WEBGRASS
| -------------------------------------- | --------- |
| Student | Mayank Agrawal |
| Organisation  | OSGeo - Open Source Geospatial Foundation |
| Mentor Name  | Massimo Di Stefano , rashadkm |
| GSoC proposal | https://summerofcode.withgoogle.com/organizations/6273632556810240/?sp-page=3#5320589585678336 |



### About-
---
This idea will focus on the development of web based GUI for the Grass “WebGrass” where people can use Grass modules through a web browser without actually installing GRASS. GRASS will be running on a server. The user interface will be built using wt web toolkit. Wt provides C++ API for developing web widgets. Wt is a page based framework. This means the web application written in Wt has are close to be alike desktop application. Wt’s Singal slot mechanism inspired from Qt allows to connect events from Wt widget to javascript calls. Also this can be the first step in making a Enterprise wide FOSS4G tool where GRASS is running on the server and user can use it with any client, processing being done on the server. In future, a cloud based application deployment can be done.

### Overview-
---
The main User interface will have - 
* Authorization module for user to login ( A Basic authentication service will be implemented which will store session id )
* Mapset location wizard
* Openlayers based map canvas
* Menu bar as grass desktop have
* Toolbar with
    1. Pan
    1. Query
    1. Zoom in-out- to box- to layer- to region
    1. Save to img mapcanvas
    1. Save display extent to region



### Timeline
---

| Start Date   |  Task |
| ------------- | ------------- |
| Before 23 April | Setup a personal wiki for weekly updates and project discussions.   |
| 23 Apr-23 May | Community bonding period. Work on the initial code written by Rashad at LSI lab. This code was written for a Proof of concept and not for any production use. Even though the implementation is done with the ultimate goal in mind. Based on the existing code define a simple uml diagram. This will finally be uploaded to grass wiki.  |
| 23 May-26 May | Understanding Command line parsing for different modules of the GRASS.  |
| 26 May- 9 June | Implement a wt based interface for GRASS’s g.parser. This include all kinds of wt widgets. No signal slot connection will be done this week. By end of this week the parser will be tested on a grass modules. Like r.average,r.buffer,v.buffer,v.build  |
|  9 June - 19 June | Authorization system integration. Testing of the implementation.  |
| 19 June- 2 July | Understanding current Mapset Location Wizard and its implementation.  |
| 25 June - 27 June | Mid Term Evaluation  |
| 27 June - 2 July | Remaining implementation of Mapset Location WIzard and testing its implementation. |
| 2 July - 6 July | Implement a initial version of map canvas using openlayers by WObject::doJavascript() calls for testing maps. |
| 6 July - 15 July | WebGRASS menubar implementation. This will be the exact replica of the desktop grass gis taken from menudata.xml.|
| 5 July - 23 July | Implement some of the action in menubar and keep but deactivate those needs extra care. |
| 23 July - 27 July | Testing the integration of the developed UI with the backend libraries . |
| 27 July -  4 Aug | Implementation of the Security Concerns listed above. |
| 4 Aug - 11 Aug | Final testing.  Solving bugs and issues raised. |
| 11 Aug - 18 Aug | Deployment of the solution on the server.Most probably it will be deployed on the LSI server.Other grass developer can have a look at this and report issues if there any. |
| 18 Aug - 23 Aug | Final Evaluation |