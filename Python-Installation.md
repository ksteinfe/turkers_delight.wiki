# Installing Python and Module Management Tools
The instructions shown here will guide you through the installation of Python and related module management tools that we'll be using for this class.

## Python
1. [Download](https://www.python.org/download/releases/2.7.8/) and install python 2.7.8 
 * By default, Python should install to **C:\Python27**, which we will refer to below as your "Python Installation Directory". If you choose to install to a different location, please adjust the following instructions accordingly. 
2. Verify that you have successfully installed Python.
  * Open an explorer window and navigate to **C:\Python27**.
  * Holding down the SHIFT key, RIGHT-CLICK on a blank area of the explorer window for this folder and select "Open Command Window Here", as seen in the image below. This will open a command prompt with the directory set to this folder.
  * [[images/open_command_window_here.png]]
  * In the command prompt window, type ```python```. You should then see three greater-than signs which indicate that you are now communicating with the Python shell. Try a few python commands as seen below. If this works, you've successfully installed Python! Sadly, running Python in this way will only work in this one folder until we complete some more steps below.
  * [[images/python_test_directory.gif]]
3. Set the system paths, which will let our computer know where to find the Python executable file so that we may easily run Python from the command line.
  * Open the Environment Variables Dialog
    * Right-Click on "My Computer" or "This PC" and select **Properties**
    * The following dialog will appear. Click on "Advanced System Settings" as shown below.
    * [[images/system_settings.png]]
    * Now we'll see the Advanced System Properties dialog. Click on "Environment Variables" as shown below.
    * [[images/system_properties.png]]
    * Finally, we've arrived at the Environment Variables dialog shown below. This dialog show us a number of variables, typically paths or locations of important files or folders, used by various pieces of software on your computer. Mucking around in here could break software that you already have installed that rely on these variables, so **be careful** and don't delete anything that is already here! There are two types of variables shown, System Variables and User Variables. We should only mess with the latter, user variables. Each variable may contain multiple paths separated by semicolons. Notice the variable on my computer named PYTHONPATH, shown below, includes "C:\Windows" followed by a semicolon, followed by "C:\Windows\System32\...". That's two paths associated with the variable PYTHONPATH. To edit an existing variable, select it and then click "Edit" (marked below in red). To create a new variable, just click "New..." (marked below in blue).
    * [[images/environment_variables.png]]
    * After clicking "Edit" or "New", the Edit System Variable dialog will appear (as seen below). Variable strings can be quite long and the available space to edit in the dialog box is limited, so I sometimes copy-paste the entire value into Notepad or something similar to do my edits, such that I don't miss a semicolon. As you edit, be sure to separate all paths (both new and existing) with semicolons.
    * [[images/edit_user_variable.png]]
  * User variables under PATH should include:**C:\Python27;C:\Python27\Scripts;C:\Python27\Tools\Scripts;**
  * and under PYTHONPATH:**C:\Python27;C:\Python27\Scripts;**
  * Apply and close all changes to all the dialog we've opened in the steps above.
  * Time to test this out: as described above, holding down the SHIFT key, RIGHT-CLICK **on your desktop** and select "Open Command Window Here". This will open a command prompt with the directory set to the folder containing all the items on your computer's desktop.
  * In the command prompt window, type ```python```. You should again see three greater-than signs which indicate that you are now communicating with the Python shell. Try to check your PYTHONPATH variable, as seen below. If this works, you've successfully appended system paths to the Python interpreter!
  * [[images/python_test_desktop.gif]]

## Module Installers
1. [Download](https://pypi.python.org/pypi/setuptools) and run ez_setup, the documentation for which may be found [here](https://pythonhosted.org/setuptools/easy_install.html). The recommended way to bootstrap setuptools on any system is to download ez_setup.py and run it using the target Python environment. To do this:
  * [Download the setup python script](https://bootstrap.pypa.io/ez_setup.py), saving it to your desktop.
  * As we've done before, holding down the SHIFT key, RIGHT-CLICK **on your desktop** and select "Open Command Window Here". This will open a command prompt with the directory set to the folder containing all the items on your computer's desktop.
  * In the command prompt, type the following command: ```python ez_setup.py```, which should do all kinds of crazy stuff and produce all kinds of crazy messages.
  * Look through the crazy messages that result from the step above. If you find the word ERROR or something similar, then something went wrong. Otherwise, great!
 
2. Open a command prompt anywhere (as described above), and type the following command: ```easy_install pip``` 


 https://pythonhosted.org/setuptools/easy_install.html
