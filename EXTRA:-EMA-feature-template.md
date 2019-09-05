# EXTRA: EMA FEATURE TEMPLATE
	

You can think it is a bit boring generate the View/ViewModel/State/Navigation classes to implement a feature, but don`t worry, EMA has a template that do it for you!!!

It is in [.ftl format] (https://www.i-programmer.info/professional-programmer/resources-and-tools/6845-android-adt-template-format-document.html) and once you have installed it, you only have to write the name of the feature and the classes will be generating according the options selected.

As it is recommended in this document, you should create base classess as wrappers for EMA classes, so it is recommendable modify the template files according your needs.

To install it you have to follow the instructions:

Paste the folder in:

***Windows:*** 

Archivos de programa -> Android -> Android Studio -> Plugins -> Android -> Lib -> Templates -> Other 


***Mac:*** 

Show content of Android Studio folder

Contents -> Plugins -> Android -> Lib -> Templates -> Other 

Restart Android Studio if you have it opened, and then you will see:

***EMA Template***

![EMA Template](https://github.com/babel-cdm/EMA/blob/develop/documentation/EmaTemplate.png)

Once you have been selected the EMA feature, you fill the values:


* ***Functionality name (Mandatory):*** The name of the feature. Ex: Home

* ***Hierarchical ViewModel Parent (Optional):*** The name of the parent of ViewModel if it extends from some class.

* ***Create navigator:*** If you want to create a Navigator for the class.

* ***Navigator name:***  The name of the navigator you want to use.

* ***Hierarchical Fragment Parent (Optional):***  The name of the parent of Fragment if it extends from some class.

* ***Add activity to functionality:*** If you want to create a Navigator for the class.

* ***Hierarchical Activity Parent (Optional):***  The name of the parent of Activity if it extends from some class.


![EMA Template2](https://github.com/babel-cdm/EMA/blob/develop/documentation/EmaTemplate2.png)

Finally you will see the classes created.



