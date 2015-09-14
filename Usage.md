#Usage

* Set up environment using the [[Installation]] tutorial.
* Check out this repository
* Import Projects
* Set up a new Run configuration
*  Eclipse Application
*  VM arguments: -Dosgi.requiredJavaVersion=1.5 -Dhelp.lucene.tokenizer=standard -XX:MaxPermSize=512m -Xms40m -Xmx512m -Dosgi.bundlefile.limit=120 -Dmagicdraw.use.dialog.auto.dispose=false -Dmagicdraw.use.popup.dialog=true -Dmagicdraw.dir="---Magicdraw directory---" 

![run config](./images/runconfig.png)

* Start the run config
* Select the MagicDraw perspective

![perspective](./images/selectperspective.png)

* Select MagicDraw/Open project
* Open the example project contained in the repository
* Import the example project in the runtime workspace
* Open the MD Validator View via the window/show view/other menu

![openview](./images/openview.png)

* Load the patterns from the .eiq file contained in the example project

![load](./images/load.png)

* Validate the model using the MD Validator view

![validate](./images/validate.png)

