##Text of GTP notes and Parker comments on one-on-one meeting

Hi All -  



A couple of clarifications on Willy's summary.




1 - Modelers should be able to specify combinations of criteria that don't make sense so that the gui does not allow these to be run (need to think about what these combinations might be).  




2 - I don't understand this point




3 and 4 - If a user is going through the tabs making changes in setting up a scenario, keep a running list of what has been changed so far, relative to a standard starting point. We also discussed that this is basically already enabled by the user saving their scenario and looking at the CLS file as a summary of assumptions...  One idea was to have a reset button so they could go back to square one - thinking about this some more now we actually already have this - the user just clicks on the D1485, D1641, or BO button.  




5 - Here's an analogy.  You don't need access to the cloud to use Microsoft Word to write a document, or to use Visual Studio to write a fortran or C program.  I just can't get my head around why we should be required to have access to the internet to use a GUI to prepare a CalLite model.  




6 - transferability of scenarios among modelers is an important aspect of what we do.  




During the course of our conversation, I mentioned how much the scales of both the GUI and CalLite model have grown since our initial development. The point being that ultimately the GUI structure needs to be generic enough but/and robust enough to accommodate both what we need/do now and what we may need to do in the future, which is hard to predict!  I promised Willy I would send him the docs with our initial tech specs - they are attached (date stamped 9/8/2010!!).  




Thanks,

Nancy









On Tue, Mar 22, 2016 at 12:59 PM, Willy Wang <willy.wang@touchpointsinc.com> wrote:






Dear Nancy and Jun: 


     Here is the meeting minutes for the One on One with CalLite GUI users in USBR.
Please let me know if you need to add anything I may missed.

Thanks,
--Willy


One on One with CalLite GUI users in USBR

 
Attendance: Jun Wang, Nancy Parker & Willy Wang

 
1.CalLite GUI needs to have the ability to detect the software is being used in wrong way and report and creating rules to prevent it 


2.The dynamic UI should allow it to turn on and off 1 part of controls on the display.


3.It will helpful to provide the modeler the option to reset to the default value after updates.


4.It will helpful to have audit records created for all changes the modeler did on CalLite_GUI.


5.Nancy expressed the concern about the approach that modeler may need to have access to cloud to run the CalLite_GUI.


6.There should be a way to share scenario data in a secure way if database or cloud approach is used.


7.Jun expressed the concern about the current project was not developed following object oriented design principles which may cause some of the maintainability issues.







-- 

Nancy Parker 
U.S. Bureau of Reclamation

Denver Technical Services Center

Water Resources Planning and Operations Support

303-445-2532

nparker@usbr.gov