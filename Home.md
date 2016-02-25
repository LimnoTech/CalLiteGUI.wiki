Eclipse and CalLite GUI Setup Instruction

•	Download 32-bit version of Eclipse Mars release.
o	Navigate to link below, choose a mirror site on left-hand/middle of screen
http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/mars/1/eclipse-java-mars-1-win32.zip

o	Main download site is linked below, if the release link above is no longer active.  
http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/mars1

o	After installing Eclipse, and upon first launch, you be required to define a “Workspace.”  Create a new directory of your choosing and assign it as the Workspace.  All of the source code (edits and synched) will be placed here

•	Download and install 32.bit Java Runtime Environment (version 1.7)
http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html

You must click the radio button labeled “Accept License Agreement.”   Then choose to download the x86 windows installer: 
Windows x86 Online	0.89 MB  	  jre-7u80-windows-i586-iftw.exe


You may need to create a free Oracle account, or log in if you already have one.

•	Ensure that JRE 1.7 is the active installed JRE in Eclipse.
o	In Eclipse, go to Windows->Preferences.   Expand the “Java” item in the tree and then “Installed JREs.”  Toggle on only jre.1.7.xxx
o	If jre1.7 or jre7 are not showing up in Eclipse, you may have to manually add the reference to it.  It should be in “C:\Program Files (x86)\Java” or similar.

•	Create a GitHub account, if you do not already have one.  Once created, send Tad an email with your GitHub username and he will add you to the CalLite repository.
https://github.com/join


•	Download GitHub for Windows
o	Requires Windows 7 or newer
https://desktop.github.com/ 

o	After installing GitHub for Windows, open the application.  You may be asked to login.  If you are asked to enter an “Enterprise server,” click “Skip”
o	If you were added to the repository (by Tad) it should show up as connected


•	Connect to github CalLite repository.
o	Under File menu, select Import.
o	Expand “Git” item in tree, and select “Import from Git”
o	Select “Clone URI” and accept the prompts that pop up.


•	Set Java build environment
o	Right-click on the project
o	Select properties
o	Java build path
o	Library > Add Library > Add JRE SYSTEM Library
o	Execution Environment
o	Select JavaSE-1.8
o	Remove JavaSE System Library 1.6 (or 1.7)
o	Finish


