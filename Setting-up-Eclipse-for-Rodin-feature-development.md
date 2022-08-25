# Introduction
This page describes the setting up of Eclipse for Rodin plugin development. Overall, we are going to use the latest version of Eclipse as the development platform, while using Rodin and (possibly older) the version of Eclipse that was used to build Rodin. Currently, the following platforms are used. At the time of writing (August 2022), the following platforms are used.
* Eclipse IDE 2022-06 (Modelling package)
* Rodin 3.7.0 (built with Eclipse 2021-12)

# Download and install the latest Eclipse
The latest version of Eclipse can be downloaded from http://www.eclipse.org/downloads/packages/. We are going to use the *Modeling Tools* package. Download and follow the instructions to install Eclipse on your operating system.

# Install XText into Eclipse
We now can install additional development plugins, e.g., XText into the newly installed Eclipse. The following instructions are tested for Eclipse 2022-06 Modelling.

* Launch Eclipse 

* Go to Menu *Help -> Install New Software*

* From the dialog, from the dropdown list for **Work with:** select *Latest Eclipse Simultaneous Release - https://download.eclipse.org/releases/latest*.

* In the text field below, type *XText*, a list of features matching *XText* will be shown.

* Select *Xtext Complete SDK* (e.g., `2.27.0v20220530-0508`), and click *Next*

* Review the list of features then choose *Next* from the dialog page

* Accept the license agreement and choose *Finish* from the dialog page

* Choose *Restart Now* to restart Eclipse. 