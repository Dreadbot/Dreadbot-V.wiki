#Programming Setup Instructions#

For the sake of simplicity, this guide assumes you've read through and followed the instructions found on [FIRST's "Installing Eclipse" guide](http://www.usfirst.org/sites/default/files/uploadedFiles/Robotics_Programs/FRC/Game_and_Season__Info/2015/Installing_Eclipse_C_Java_for_FRC_2015.pdf). Note that to successfully complete the installation/setup of Eclipse, you'll need either Windows XP or higher (the driver station requires Vista or higher), Mac OS X, Ubuntu Linux, Debian Linux (jessie or above), or possibly Arch Linux.

##Recommended Software##

+ Git, at Bare Minimum (c). It can be operated through the terminal if you so desire.
+ [SourceTree](http://www.sourcetreeapp.com/) - Windows, Mac (free)
+ GitG - just do 'sudo apt-get install gitg' - Linux (free)
+ [FRC Driver Station](https://decibel.ni.com/content/docs/DOC-34731) - needed to drive any FRC robot but not necessary

Because of its relatively poor interface/way of displaying branches, the GitHub GUI is NOT reccomended.

##Configuring Your Eclipse##
Okay, regardless of how you're accessing Git, you'll need to set up Eclipse to load your project. For that, you'll need to create a new project. Do this by going to File>New>Project, then creating an FRC robot project. From there, right click your project in the project file browser, then select Import. Under "General", select "File system". When it asks you do, input the path to the root directory of the repository on your computer. Select the folder "lib" and "src", then click the "Advanced" button on the bottom and enable "Create virtual links". Then hit OK and you're all set up.

Note that any time files are added or removed, you'll need to add them to your project manually using the above process. This process lets you keep your eclipse repository - and thus configurations - separate while letting you work directly with the files.