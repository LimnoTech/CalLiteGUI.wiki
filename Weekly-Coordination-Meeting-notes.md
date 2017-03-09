**Call-in:** 734-821-3102, passcode 366#  
**WebEx:** https://limno.webex.com/limno/j.php?MTID=mcd741108c19f7a669d2347300a438b38, password "Phase3"

## Thursday 3/2/17

Attending: Holly, Jun, Tad, Taraky

* _Testing_. Holly has completed initial testing on Task 3-5 code changes, which LimnoTech will review. This does not include WMA updates and other new functionality from DWR.

* _DWR Contributions_. Taraky will provide WMA and Power Module updates to LimnoTech for inclusion in testing; Tad needs to provide guidance on how to push committed changes. Taraky will also coordinate DWR input on GUI modification uses cases.

* _Code Structure Workshop_. Jun, Tad and Taraky agreed that this workshop would need to take place after CWEMF. The workshop will be led by Willy and provide modelers with a level of insight into code sufficient to allow them to comfortably make code changes if needed to implement certain GUI modifications that are beyond XML/GUI_Links changes.

* _Other Documentation Updates_. Jun reiterated the importance of UML diagrams to documenting relationships between components and classes. Tad agreed that sufficient documentation of class interdependencies would be provided in the final deliverable.

* _Invoicing Remaining Work_. Tad requested permission to invoice in part (50% of Tasks 3, 4, and 5) to cover work already done. Jun indicated that Reclamation was OK with this, but would also like DWR's concurrence, which Taraky would look for.

* _Next Call_. Tad suggested 1 PM PT/4 PM ET Thursday 3/9.

## Thursday 2/23/17

Attending: Holly, Jun, Tad, Taraky, Willy

* _Testing_. Holly noted that she had begun testing.

* _DWR Updates_. Taraky provided information on intended DWR Power Module implementation, and agreed to start working on implementation as a standalone batch file that could be worked in to GUI.

* _Documentation_. An extended discussion was held establishing the importance of a code structure workshop where Touchpoints and LimnoTech would explain the structure of the final product in terms that make it possible for model developers, or independent GUI developers, to understand the basic structure and identify where code changes would need to be made to realize new capabilities. Reclamation and DWR agreed that it would be reasonable for them to provide example use cases so that the workshop could focus on "real" needs. Jun noted that the class diagrams in the current documentation could use enhancement. Initial target is to hold workshop the week of 2/27.

## Wednesday 2/15/17

Attending: Jun, Tad, Taraky, Willy

* _Documentation_. Additional documentation was received, DWR and Reclamation to provide comments later.

* _Code development_. Tad noted that Task 3/4/5 code is being delivered for internal testing.



## Wednesday 2/8/17

Attending: Jun, Taraky, Tad, Willy

* _Documentation_. Willy and Mohan are working on requested documentation updates.

* _Resizing_. Tad reported on discussions of Swing resizing with Nicky, and will implement some tests for discussion with Nicky.

* _Code development_. Tad is preparing to turn over code for next round of testing.

## Wednesday 2/1/17

Attending: Jun, Nancy, Taraky, Tad, Willy

* _Documentation_. Jun requested additional work on documentation. Willy agreed to look into additional javadoc, implementation of Doxygen, and development of relational and activity diagrams. A training workshop was also discussed to deliver a big-picture view of the code.

* _Resizing_. Tad presented some additional examples for handling larger-sized windows in the GUI. The examples, which used GridBagConstraints.ipadx and .ipady, showed how different dashboards provided different results using an automated adjustment of ipadx/ipady values. 

## Wednesday 1/25/17

Attending: Jun, Taraky, Tad

* _Resizing_. Tad presented some alternatives for handling larger-sized windows for the GUI.

* _Testing and delivery schedule_. Tad noted a schedule adjustment, with internal testing starting the week of 2/6 in stead of 1/31. 

* _Documentation_. Tad noted that some diagramming tools are available to make diagrams easier, though initial results shown are too complex. Jun indicated that he would provide full feedback on documentation.

## Wednesday 1/18/17

Attending: Jun, Taraky, Tad

* _Resizing_. Tad presented some initial alternatives for handling larger-sized windows for the GUI, and suggested workflow for special handling of DEFAULT.CLS file.

* _GitHub_. Tad noted that he would rename the San Luis branch to develop to follow standard practice.


## Wednesday 1/11/17

Attending: Taraky, Tad

Tad and Taraky discussed how to work together on code.


## Monday 1/9/17: Technical and Documentation Discussion

Attending: Jun, Nancy, Nazrul, Tad, Taraky, Willy

**Purpose of meeting**: Review and discuss current DWR and Reclamation documentation and feature/issue concerns.

1. _Special handling for default scenario_. Reclamation and DWR emphasized the importance of never allowing overwriting of the DEFAULT.CLS file. _Tad will draft a workflow/specification for review by 1/18/17_ that considers:

 - Treating "Save" of Default.CLS as "Save as", providing appropriate messaging

 - Adding a "Reset to Default" button to run settings screen (with confirmation dialog)

 - Make DEFAULT.CLS read-only

2. _Icon for executable_. DWR and Reclamation asked for the file that starts the GUI (.jar, .bat, .exe) to be easy to identify and to have a CalLite icon associated with it. There should only be one GUI jar/exe/bat file in the root GUI directory in order to avoid confusion, and attention should be paid to the semantics of the name - e.g. "CalLiteGUI" or "RunCalLiteGUI" - and to proper operation in a network install. _DWR will provide the current CalLite icon (.ico) file, and will also look into previous packaging of the deliverable to help evaluate the need for using a .exe file_.

3. _Documentation_. Reclamation and DWR expressed a concern that documentation was not complete for the Task 2 deliverable. Willy explained that the documentation consists of a high-level design document combined with in-line comments that are turned into a set of browsable javadoc pages. Access to the javadoc pages had not been clearly explained, so DWR and Reclamation had not been able to review to their satisfaction. _Willy will provide all with a copy of the javadoc pages for Jun and (possibly) RMA to review and establish suitability_.
 
4. _Status of Task 3 and DWR Review issues_. Tad and Willy confirmed the receipt of DWR's late October comments and Nancy's November comments, and explained that Touchpoints had worked to address comments which were related to the redesign, leaving some of the issues for LimnoTech to address as existing Task 3 issues. Tad also confirmed that DWR and Reclamation's comments were being considered in the current (Task 3/4) effort in January. 

5. _Maximization of window_. There was an extended discussion of the newly added (Task 2) capability for resizing the GUI window. Tad agreed with Reclamation and DWR that the current implementation could provide unaesthetic results. This was followed by an extended discussion of the need to maintain the component layout provided by modelers under different screen sizings, leading to the current implementation which maintains original positions and sizes. _By 1/18/17, LimnoTech will review options for making the appearance more attractive_, including automatic resizing (if feasible) or addition of aesthetic border/framing elements. 

6. _Splash screen_. DWR and Reclamation noted the importance of having a splash screen, which had temporarily been disabled. This feature will be reinstated.

7. _WSI-DI execution_. There was a brief discussion of the current issues with running in WSI-DI mode. LimnoTech and DWR believe that there is a path forward based on adding code to save the current scenario prior to running WSI-DI, but _DWR will continue to review the development details for the WSI-DI code and share any findings with LimnoTech._

8. _Schedule notes_. All agreed to moving the weekly coordination meeting to 9:30 AM PT Wednesday to take advantage of potential synergies with biweekly CalLite model developers' meeting. Tad indicated his expectation that Tasks 3 and 5 will be coded by the end of January. 

## Tuesday 1/3/17

Attending: Dan, Jeanna, Jun, Nancy, Tad

* _Hot issues_. Nancy and Jun noted that there were some particular issues of concern with documentation and features. Tad agreed to set up a call for Monday 1/9/17 to review these issues.

* _Testing and delivery schedule_. Tad suggested that Task 3 and Task 5 issues would be addressed by the end of January and testing and Task 4 development could start in February.

* _Other_. Tad suggested moving weekly coordination meeting to Wednesday morning to be adjacent to model developers' meeting.

## No meetings Thursday 12/22/16 and Thursday 12/29/16 due to holidays
 
## Thursday 12/15/16

Attending: Dan, Tad

* _Coding plan_. Tad and Dan discussed short-term assignments, including consideration of how to best integrate sliders into the GUI and review of code for familiarization.

## Monday 12/12/16 - Supplemental WMA GUI Review Call

Attending: Nancy, Tad, Taraky

Taraky presented and discussed the pre-existing GUI designs for the new CalLite WMA modules. There was an extensive discussion of the utility of, and then the specifications for, slider controls in the GUI, which Tad will investigate. Nancy, Tad and Taraky also reviewed development activity plans, and confirmed that LimnoTech will start working on Task 3 (legacy issues) and Task 5 (new features - power module) immediately, with the expectation of delivering usable (not fully tested) code to DWR in early January. Taraky will be the lead contact at DWR for all matters.

## Thursday 12/8/16

Attending: Jun, Tad, Taraky

* _DWR module development schedule_. Taraky confirmed that DWR is committed to completing WRESL code changes by January 31, 2017. Tad and Taraky agreed that LimnoTech would be able to proceed on addressing Task 3 (legacy issues) and Task 5 (new features, e.g. Power Module) immediately.

* _WMA GUI Review Call_. Taraky and Tad agreed to schedul a call for Monday 12/12 to review Task 4 WMA GUI elements already in the GUI.xml file.

* _Miscellaneous_. Tad and Taraky discussed logistics for DWR access to latest code base and coordination of branches to avoid unwanted synchronization issues.

## Thursday 12/1/16

Attending: Jun, Tad, Taraky

* _Task 2 deliverable_. Taraky confirmed acceptance of the Task 2 deliverable, agreeing that all non-legacy concerns had been addressed.

* _No-cost extension_. Tad noted that Reclamation had approved a second no-cost extension for the project. At Jobaid's suggestion, the completion date was extended to April 30, 2017. Jun brought up the importance of coordinating DWR model development with GUI development.

* _CalLite WMA status_. Tad and Taraky discussed the status of the additional CalLite WMA components and agreed to schedule a meeting for review of the WMA GUI needs.

* _Power Module and WSI-DI generation needs_. No progress reported.

## Thursday 11/24/16 - No meeting - Thanksgiving!

## Thursday 11/17/16

Attending: Holly, Jun, Tad, Taraky, Willy

* _Task 2 Deliverable_. Willy and Holly confirmed that the Task 2 Deliverable is finalized, and requested final acceptance testing - to be done by Taraky.

* _No-cost Extension_. Per Jun's request the previous week, Tad presented a recommendation to extend thr project by two months to end February 28, 2017. Jun will take up with contracting.

* _Tasks 3-5_. Taraky presented additional information about power module and new Facilities choices for consideration in code review and development for the next internal phase.

## Thursday 11/10/16

Attending: Jun, Tad, Taraky, Willy

* _No-cost extension_. Tad reported on conversations with DWR about anticipated schedule for additional Water Management Actions, and recommended strongly that a no-cost extension be requested. Jun asked for input on necessary duration, Tad will advise after further review. 

* _GTP Responses to Reclamation/DWR Comments_. Willy noted what items had been addressed and requested clarification on two items in order to complete Task 2.

* _Power Module and WSI-DI generation_. Tad and Taraky discussed timing and details for implementation of new functionality to handle the added power module outputs, and Taraky provided additional detail on how WSI-DI generation was not working.

## Friday 11/4/16

Attending: Jeanna, Jun, Tad, Taraky, Willy

* _Testing update_. Testing results and comments from Reclamation and DWR have been provided; GTP will review and follow up with Taraky as needed for clarification.

* _Specifications for Tasks 3-5 and schedule implications_. LimnoTech brought up the concern that DWR and Reclamation might not be able to provide specifications in time for the project team to complete the remaining tasks by January 31, 2017, and suggested that an additional extension might be in order. Tad will talk with Taraky next week about the first round of specifications and provide Jun with a specific recommendation.

## Thursday 10/27/16

Attending: Jun, Tad, Taraky

* _Testing update_. Taraky will wrap up his review of the testing report and give to to Nazrul today; delivery of consolidated comments is anticipated in the next few days. Tad will set up a meeting if necessary to review and dive in to the comments.

* _Specifications for Tasks 3-5_. Taraky will be able to work on these starting next week. Tad and Taraky will communicate to coordinate a meeting next week to look at DWR/Reclamation specifications for new features and identify any areas that could benefit from redirection or improvements.

* _Code availability_. Tad will reach out to Willy to identify appropriate timing for providing code access to RMA (for QC) and LimnoTech (for development).

## Thursday 10/20/16 - MEETING CANCELLED

## Thursday 10/13/16

Attending: Holly, Jun, Tad, Taraky, Willy

* _Testing update_. Holly and Willy reported that the second round of testing is complete and that they are comfortable sending on the current version. Attention will be paid inthe transmittal to explaining the open issues in the testing document, which include pre-existing issues, suggested enhancements, and unclear items. Taraky noted that DWR is heavily booked in the upcoming week, so 10/28 is a better date to expect comments.

* _Specifications for Tasks 3-5_. Taraky indicated that the week of 10/24 is more feasible for getting initial requirements back to the Team.

## Thursday 10/6/16

Attending: Holly, Jeanna, Jun, Tad, Taraky, Willy

* _Project management_. Tad started off by noting that the project status update would be delayed until the next meeting, at which time hours through September should be available from all. 

* _Testing update_. Holly and Willy reported that the second round of testing is well under way and basically complete. There are some small issues remaining to be addressed that GTP should address by mid next-week; one issue of larger concern is problems with javaheclib.dll and its contribution to inconsistent operations on different testing machines. This may be related to Java and Windows version and 32-bit v. 64-bit; GTP is investigating. Taraky indicated that he was wavailable for testing under Windows 10, so we will use him as part of the process.

* _Specifications for Tasks 3-5_. Taraky will check with Nazrul and e-mail an update by COB Friday 10/7. 

## Thursday 9/29/16

Attending: Apoorv, Holly, Tad, Taraky, Willy

* _Testing update_. Holly reported that the first round of testing is done, and the process worked well with addressing showstopper issues on the fly during testing. Next version will be posted by beginning of next week; WSIDI generation question (WSIDI only seems to run one iteration) to be taken to Reclamation and DWR by Taraky for clarification, will not be fixed in this release.

* _Specifications for Tasks 3-5_. Willy noted the importance of maintaining consistency with the refined object-oriented design. Tad reviewed what's described in the existing documents, and Taraky agreed to have mockups/demos for the new specs by 10/13/16.

## Wednesday 9/22/16

Attending: Holly, Jun, Tad, Taraky, Willy

* _Testing_. Testing is moving along well, some adjustments being made to accommodate more detailed implementation of testing. Willy was comfortable with having the last tests done early next week.

* _Tasks 3-5 Specifications_. Tad suggested that the existing specifications be reviewed at the next call (9/29) and that draft specifications be developed by mid-October.

## Thursday 9/15/16

Attending: Holly, Jun, Tad, Taraky, Willy

* _Status Update_. Monthly status update was presented. Labor usage is a little ahead of completion percentage, but may not yet account for Task 3 defect fixes and enhancements addressed in Task 2. Regardless, resources will be sufficient for project completion.

* _Schedule Updates_. Tad presented updated schedules for deliverables and invoicing. After discussion, the suggested schedules were accepted with one adjustment for earlier initial invoicing of Task 2.

* _Schedule For Reclamation/DWR Input_. Tad presented recommended dates for necessary input, including review of test plans (ASARP), specifications (mid-October), and acceptance testing (late October)

* _Responses to RMA Comments. GTP will provide responses to RMA by the end of the month.

## Wednesday 9/7/16

Attending: Holly (?) Jun, Tad, Taraky, Willy

* _Project Coordination_. Tad advised Jun that with the refactor/rewrite activity ending, the RMC project team would like to suggest an updated schedule for deliverables and payment that also calls out when Reclmation/DWR input would likely be needed. The updated schedules will be prepared before the next coordination call so that they can be discussed on the call.

* _Testing Plan_. The plan is being prepared and will be submitted to Reclamation next week for review and comment.

## Thursday 9/1/16

Attending: Holly, Jun, Nazrul, Tad, Taraky, Willy

* _RMA Comments_. GTP will respond to RMA comments on design documents, though willy noted that it would not be feasible to act on design pattern suggestions.

* _Testing Plan_. Reclamation and DWR provided input on testing plan coverage, and agreed that the initial approach covering defects, features, and enhancements would work. Holly will work on fleshing out the plan along the lines suggested by RMA. GTP will make the current version available to Holly for her testing.

## Thursday 8/25/16

Attending: Holly, Jun, Tad, Taraky, Willy

* _Testing_. Holly, Tad and Willy agreed that coverage should be based on lists of issues (defects and enhancements), and the specification documents. We will seek input from DWR and Reclamation on the plan.

* _Rewrite Status_. Willy noted that rewrite/refactoring is mostly done and ready for testing; code will be posted to GitHub.

## MAY - AUGUST

Coordination was turned over to GTP during this period, and weekly coordination calls were not regularly held. Documentation of specifications and design decisions capture the output of GTP-led meetings during this period.

## Thursday 4/28/16

Attending: Apoorv, James, Jeanna, Jun, Nancy, Nazrul, Tad, Taraky, Willy

* _Project Coordination_. A brief discussion was held to clarify contract expectations, during which Reclamation re-emphasized the flexibility of the contract scope to support different approaches for redesign, refactoring, rewriing and re-use. All agreed that additional hours were not required for Touchpoints and other RMC team members to investigate options.

* _Update on Task 2_. Apoorv walked through parts of detailed requirements documents to bring project participants up to speed on what the highest level of specificity would look like for describing required functionality. This level of specificity would greatly reduce uncertainty in estimation of hours required for implementation. Tad clarified that the requirements document would NOT include descriptions of GUI functionality implemented by model developers, but WOULD include descriptions of functionality needed to support model developers' use of the program to realize customized CalLite GUIs. Willy then presented initial thoughts on program architecture and ensuing discussion established that Reclamation and DWR do not expect additional (different) requirements to be added to support planned model developer enhancements to the GUI.

* _Assignments_. As an exercise, Tad will draft requirements text for dynamic controls based on the current code, and share this with the overall group for comment. The RMC Project Team will meet internally to assess contract status in advance of the monthly Project Coordination call scheduled for 5/5/16 and share any outstanding questions with James, who can evaluate if any warrant consideration by his contracting colleagues.

## Thursday 4/21/16

No call - no activities while Reclamation and DWR are reviewing recommendations.

## Thursday 4/14/16

No call - face-to-face meeting presenting review results at Reclamation.

## Thursday 4/7/16

Attending - James, Jeanna, Jun, Tad, Willy

* _Project Coordination._ RMC Project Team presented hours to date and estimated completion for project, and agreed to review allocation of hours expended following discussion with Reclamation.

* _ Update on Task 2 - code review._ Reclamation and Project Team agreed to schedule overview presentation of review for Thursday 4/14 and delivery on Friday 4/15. Project Team discussed format and arrangement of review findings, and Reclamation noted again the importance of considering all options in evaluation.

## Thursday 3/31/16

CALL CANCELLED

## Friday 3/25/16

Attending - Jun, Tad, Willy

* _Update on Task 1 - updating Java, Jenkins (Dan/Tad)._ Jenkins is status quo due to power outage-related disruptions at LimnoTech, GTP has confirmed that DWR fix works after shifting to 32-bit Eclipse.


* _Update on Task 2 - code review (Willy)._

>_Met with Tad to discuss how to use code review tool results from PMD, FindBugs and CheckStyle._ Tad will review style settings, cut-and-paste detections, and critical errors to provide input to GTP for review document.

>_Met with USBR to get user input on CalLite._ USBR emphasized on importance of dynamic UI, starting a discussion of the use of a database for driving GUI behavior. Availability/capability of DWR/Reclamation staff to support alternate approaches (DB, XML, ...) for GUI configuration is an important consideration that might be addressed with Excel-like 
editing of database. [Additional notes ...](https://github.com/LimnoTech/CalLiteGUI/wiki/GTP-USBR-Notes)

>_Requested all available specifications, design documents, and testing plan for consideration in code review summary document._

>_Began prototyping dynamic UI and table (grid) concepts using persistent tables._

## Thursday 3/17/16

Attending - Jun, Tad, Willy

* _Update on Task 1 - updating Java, Jenkins (Dan/Tad)._ Jenkins is status quo, DWR has provided fix (license file) for model execution which has been tested at LimnoTech and posted to GitHub.

* _Update on Task 2 - code review (Willy)._

>_Analyzing CalLite GUI project with code review tools._ GTP installed and applied Eclipse plugins for PMD, Findbugs and CheckStyle**(?)**. Call scheduled for Tuesday 3/22 to review and discuss findings, which includes suspected critical bugs and cut-and-paste snippets.

>_Underlying CalLite model._ The underlying CalLite model was not working for GTP; Java version incompatibility identified as one possible cause, LimnoTech to provide fix.

>_New services._ GTP is analyzing the complexity of writing new services to read GUI link tables (possibly based on the Hibernate ORM Java persistence library) and to save GUIS scenarios.

## Thursday 3/10/16

Attending - Jun, Tad, Willy

* _Update on Task 1 - updating Java, Jenkins (Dan/Tad)._ Tad noted reporting of CalLite model execution issues to DWR, and installation of Jenkins, though configuration is not complete. Github branch URRR created, asked for all to provide GitHub IDs to be added as collaborators.

* _Update on Task 2 - code review (Willy)._

>_Details of approach_ GTP is analyzing the structure of each GUI link table, analyzing how the link table data is being used, and meeting with users to get input on user experience and their most needed improvement. GTP is also analyzing the current way of implementing dynamic control on CalLite GUI. Jun provided input on getting Reclamation input from Nancy Parker.

>_Findings to date._ The current GUI link table introduces the most complexity on both user side and development side, so GTP is exploring the possibility of creating seed data tables to replace the linking table. GTP also observed that the current way to implement the dynamic controls is dependent on java coding changes, so is exploring the possibility of allowing users to define dynamic controls in a more flexible way.

>_Questions._ GTP requested feedback on the proposed error handling framework. LimnoTech will review.

* _Feasibility of speeding up the review process a little?_ After group discussion, consensus was that review process should not be accelerated, as original schedule is already tight.

* _Monthly report format updated to break out review, refactor and rewrite subtasks._ Per Reclamation request.

## Thursday 3/3/16

Attending - Jeanna, Jun, Tad, Willy

_1. Review DRAFT project status briefing and review status summary. Please note that some content is illustrative._ Tad presented for discussion project and revise status templates. Jun thought they were acceptable, but requested we also provide a narrative summary each week of activities.

_2. Update on Task 1 - updating java, Jenkins (Dan/Tad)._ Tad noted that a new server has been set up and confirmed that once the continuous integration server was set up that Dan, Jun, Tad and Willy would receive notifications.

_3. Update on Task 2 - code review (Willy)._ GTP  reiterated the review strategy and initial findings, including need for an error-handling framework and identification of redundant code. Jun emphasized the need for a thorough review that was not constrained by "legacy" code and practices.

## Thursday 2/25/16

Attending - Dan, James, Jun, Tad, Willy

* Dan put together an overview of setup for the project and posted it to the project wiki.

* Dan has also made initial changes to accommodate Java 8 and latest SwiXML library. Tad asked GTP to look at the current set of warnings being thrown (raw types, serialization, etc.) and advise if there are any straightforward actions they can direct LimnoTech in performing.

* Tad is working on Jenkins continuous integration server, will have Dan, Jun, Tad and Willy on notifications.

* GTP retrieved code, reviewed structure and layout. Next steps:

  * work on identified areas needing error handling - validation, business, system - error handling is uneven/minimal - looking for an overarching framework, prototyping, demo within 2 weeks


  * business units that can be reused - isolate into a service to improve maintenance, reusability, data protection. Focus is on service reusability - a few areas - parsing the inputs (tables), fileaction processing 


  * functions that are too long - looking for opportunities to split up

  * developers - identify boundaries of contracts between UI and back end. Q&A held on batch runs and boundary between back end and front end.

* Discussion was also held on weekly tracking of progress, and importance of addressing code reliability, caution to not be boxed in by current framework.

* Next meeting Thursday 3/3 to include brief project management overview.
