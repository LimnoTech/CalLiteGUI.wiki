**Call-in:** 734-821-3102, passcode 366#  
**WebEx:** https://limno.webex.com/limno/j.php?MTID=mcd741108c19f7a669d2347300a438b38, password "Phase3"

## Thursday 3/17/16

Attending - 

## Thursday 3/10/16

Attending - Jun, Tad, Willy

_1. Update on Task 1 - updating Java, Jenkins (Dan/Tad)._ Tad noted reporting of CalLite model execution issues to DWR, and installation of Jenkins, though configuration is not complete.

_2. Update on Task 2 - code review (Willy)._

    >_Details of approach_ GTP is analyzing the structure of each GUI link table, analyzing how the link table data is being used, and meeting with users to get input on user experience and their most needed improvement. GTP is alos analyzing the current way of implementing dynamic control on CalLite GUI.

•Findings to date, if any? ◦The current GUI link table introduces the most complexity on both user side and development side.
◦Explore the possibility to create seed data tables to replace the linking table.
◦The current way to implement the dynamic controls are dependent on java coding changes. 
◦Explore the possibility to allow user to define the dynamic controls in a more flexible way.

•Questions ◦Any feedback on the error handling framework?


 

3. Feasibility of speeding up the review process a little?

 

4. Monthly report format updated to break out review, refactor and rewrite subtasks (attached)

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
