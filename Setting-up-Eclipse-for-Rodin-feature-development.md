# Introduction
This page describes the setting up of Eclipse for Rodin plugin development. Overall, we are going to use the latest version of Eclipse as the development platform, while using Rodin and (possibly older) the version of Eclipse that was used to build Rodin. Currently, the following platforms are used. At the time of writing (August 2022), the following platforms are used.
* Eclipse IDE 2022-06 (Modelling package)
* Rodin 3.7.0 (built with Eclipse 2021-12)

# Setting up the Eclipse Development Platform
The latest version of Eclipse can be downloaded from http://www.eclipse.org/downloads/packages/. We are going to use the Modelling package. We now can install additional development plugin, e.g., XText into the newly installed Eclipse. 
E.g. the steps for installing XText are as follow. 

Launch Eclipse 

Go to Menu “Help -> Install New Software” 

From the dialog, choose “Add” to add a new update site 

Enter “http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/” for “Location”, “XText Update Site” for “Name”, and select “Add” 

From the dialog, browse and select “XText Complete SDK”, Choose “Next” (choose the right version of XText, may not be the latest version) 

Review the list of features then choose “Next” 

Accept the license agreement and choose “Finish” 

Choose “Restart Now” to restart Eclipse. 