### Eclipse and CalLite GUI Setup Instruction

* Download 32-bit version of Eclipse Mars release.
  * Navigate to link below, choose a mirror site on left-hand/middle of screen
http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/mars/1/eclipse-java-mars-1-win32.zip

  * Main download site is linked below, if the release link above is no longer active.  
http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/mars1
   
  * After installing Eclipse, and upon first launch, you be required to define a “Workspace.”  Create a new directory of your choosing and assign it as the Workspace.  All of the source code (edits and synched) will be placed here

* Download and install 32.bit Java Runtime Environment (version 1.8)
http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html

  * You must click the radio button labeled “Accept License Agreement.”   Then choose to download the x86 windows installer: 
Windows x86 Online	0.7 MB  	jre-8u74-windows-i586-iftw.exe


  * You may need to create a free Oracle account, or log in if you already have one.

* Ensure that JRE 1.8 is the active installed JRE in Eclipse.
  * In Eclipse, go to Windows->Preferences.   Expand the “Java” item in the tree and then “Installed JREs.”  Toggle on only jre.1.8.xxx
  * If jre1.8 or jre8 are not showing up in Eclipse, you may have to manually add the reference to it.  It should be in “C:\Program Files (x86)\Java” or similar.

* Create a GitHub account, if you do not already have one.  Once created, send Tad an email with your GitHub username and he will add you to the CalLite repository.
https://github.com/join


* Download GitHub for Windows
  * Requires Windows 7 or newer
https://desktop.github.com/ 

  * After installing GitHub for Windows, open the application.  You may be asked to login.  If you are asked to enter an “Enterprise server,” click “Skip”
  *  you were added to the repository (by Tad) it should show up as connected


* Connect to github CalLite repository.
  * Under File menu, select Import.
  * Expand “Git” item in tree, and select “Import from Git”
  * Select “Clone URI” and accept the prompts that pop up.


* Set Java build environment
  * Right-click on the project
  * Select properties
  * Java build path
  * Library > Add Library > Add JRE SYSTEM Library
  * Execution Environment
  * Select JavaSE-1.8
  * Remove JavaSE System Library 1.6 (or 1.7)
  * Finish

* Additional plugins:
  * PMD Source Code Analyzer - http://sourceforge.net/projects/pmd/files/pmd-eclipse/update-site/
  * FindBugs static Java code analyzer - http://findbugs.cs.umd.edu/eclipse 
  * CheckStyle - http://eclipse-cs.sourceforge.net/#!/
