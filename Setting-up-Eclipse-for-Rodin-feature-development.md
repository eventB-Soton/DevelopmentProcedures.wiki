# Introduction
This page describes the setting up of Eclipse for Rodin plugin development. Overall, we are going to use the latest version of Eclipse as the development platform, while using Rodin and (possibly older) the version of Eclipse that was used to build Rodin. Currently, the following platforms are used. At the time of writing (August 2022), the following platforms are used.

* Eclipse IDE 2022-06 (Modelling package)

* Rodin 3.7.0 (built with Eclipse 2021-12)

# Installing the latest Eclipse
The latest version of Eclipse can be downloaded from http://www.eclipse.org/downloads/packages/. We are going to use the *Modeling Tools* package. Download and follow the instructions to install Eclipse on your operating system.

# Installing XText into Eclipse
We now can install additional development plugins, e.g., XText into the newly installed Eclipse. The following instructions are tested for Eclipse 2022-06 Modelling.

* Launch Eclipse 

* Go to Menu *Help -> Install New Software*

* From the dialog, from the dropdown list for *Work with:* select `Latest Eclipse Simultaneous Release - https://download.eclipse.org/releases/latest`.

* In the text field below, type *XText*, and a list of features matching *XText* will be shown.

* Select *Xtext Complete SDK* (e.g., `2.27.0v20220530-0508`), and click *Next*

* Review the list of features then choose *Next* from the dialog page

* Accept the license agreement and choose *Finish* from the dialog page

* Choose *Restart Now* to restart Eclipse.

# Setting up the Target Platform
We recommend using the pre-built Target Bundle from [Rodin Bundles](https://github.com/eventB-Soton/Rodin-Bundles). The latest bundle can be found [here](https://github.com/eventB-Soton/Rodin-Bundles/releases/latest).

* Download the Target Bundle (e.g., `TG2206`) for your operating system.

* Extract the downloaded target bundle.

* Install *Atelier-B Prover* into the Rodin target bundle
    * Launch the Rodin target bundle
    * Go to Menu *Help -> Install New Software*
    * From the dialog, from the dropdown list for *Work with:* select `Atelier B Provers - http://methode-b.com/update_site/atelierb_provers`.
    * Select *Atelier B provers* (e.g., `2.3.0.416736`), and click *Next*
    * Review the list of features then choose *Next* from the dialog page
    * Accept the license agreement and choose *Finish* from the dialog page
    * Choose *Restart Now* to restart Rodin.

* Launch Eclipse (e.g., Eclipse 2022-06 Modelling)
* Go to *Preferences*
* Go to *Plug-in Development -> Target Platform* (You can use `target` as a filter keyword).
* Choose *Add* to open the *New Target Definition* page (*Target Definition* page).
* Select *Nothing* and choose *Next* to the *Target Content* page.
* Choose a name for the new target platform, e.g., `Rodin 3.7.0 TG2206`.
* Choose *Add* to open the *Add Content* dialog (*Add Content* page).
* Select *Installation* and click *Next* to the *Add Installation* page.
* Choose *Browse* and browse to the Rodin target platform (on MacOSX, it is the `Contents/Eclipse` folder in the application. For Windows select the `\rodin\plugins` folder), choose *Open* to close the *Add Content* dialog and return to the *New Target Definition* dialog.
* Choose *Finish* to close the *New Target Definition* dialog to return to the *Preference* dialog.
* Select the new target platform, then choose *Apply and Close* (a full rebuild of the workspace (possibly empty) is automatically launched).
