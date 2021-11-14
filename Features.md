CodevTT provides multiples 'domains' (per project, team, user, contract, ...).  
For each of which, plugins will display information.

Plugin|Desc|Type|Domain
---|---|---|---
Administration tools|CodevTT administration tools|Admin|Admin
Available Workforce|Man-days available in period,except leaves and external tasks|Planning|Team
Backlog per User|Check all the tasks and return the backlog per User|Activity|"Team,Project,Command,CommandSet,ServiceContract"
Messages|"Display a message wall on the homepage. Allows Administrators & team members to send messages that will be displayed on other users' wall"|Internal|Homepage
Budget drift history|Display the budget history|Roadmap|"Command,CommandSet,ServiceContract"
Burndown chart|Display the backlog history|Roadmap|"Project,Task,Command,CommandSet,ServiceContract"
Costs|Compute costs,using the UserDailyCosts defined in team settings|Financial|"Task,Command,CommandSet,ServiceContract"
Task deadlines alert|Display unresolved tasks that should have been delivered|Roadmap|"Team,Project,Command,CommandSet,ServiceContract"
Task drift alert|Display tasks where the elapsed time is greater than the estimated effort|Risk|"Homepage,Team,Project,Command,CommandSet,ServiceContract"
Effort estimation reliability rate|"Display the EffortEstim reliability rate history. rate = EffortEstim / elapsed (on resolved tasks only)"|Quality|"Team,Project,Command,CommandSet,ServiceContract"
Fill period with timetracks|Add multiple timetracks at once|Activity|TeamAdmin
Import issues|Import a list of issues to MantisBT / CodevTT from a CSV file|Import|Import_Export
Import Mantis relationship-tree to WBS|Import a mantis parent-child relationship issue structure to a command WBS structure|Import|"Import_Export,Command"
Import users|Import a list of users to MantisBT / CodevTT|Import|"Import_Export,TeamAdmin"
Task burndown chart|Display task backlog updates since the task creation|Roadmap|Task
Issue consistency check|Check for errors in issues|Risk|Homepage
Open issues seniority statistics|Statistics on the age of open tasks|Quality|"Command,Team,User,Project,CommandSet,ServiceContract"
Load History|Display the elapsed time in a period|Roadmap|"Command,Team,Project,CommandSet,ServiceContract"
Load per customfield values|Choose a customfield,return the elapsed time for each customField value|Activity|"Team,Project,User,Command,CommandSet,ServiceContract"
Load per Job|Check all the timetracks of the period and return their repartition per Job|Quality|"Task,Team,User,Project,Command,CommandSet,ServiceContract"
Load per project categories|Check all the timetracks of the period and return their repartition per project categories|Activity|"Team,Project,Command,CommandSet,ServiceContract"
Load per Project|Check all the timetracks of the period and return their repartition per Project|Activity|"User,Team,Command,CommandSet,ServiceContract"
Load per user groups|Check all the timetracks of the period and return their repartition per User groups|Activity|"Project,Team,Command,CommandSet,ServiceContract"
Load per User|Check all the timetracks of the period and return their repartition per User|Activity|"Task,Team,Project,Command,CommandSet,ServiceContract"
Management costs|Sum elapsed time on management sideTasks and compare to the sum of command provisions. Returns a result in man-days and costs|Financial|ServiceContract
Management load history|Compares the elapsed time on management sideTasks to the management provisions|Activity|ServiceContract
Move Issue Timetracks|Move timetracks from one issue to another|Admin|"Admin,TeamAdmin"
Ongoing tasks|List the active tasks on a given period|Activity|"Project,Team,User,Command,CommandSet,ServiceContract"
Progress history|Display the progress history|Roadmap|"Command,CommandSet,ServiceContract"
Reopened rate history|Display the bug reopened rate history|Quality|"Team,Project,Command,CommandSet,ServiceContract"
Remove dashboard plugins|"Remove dashboard plugins. Remove all plugins from a dashboard. This is usefull if a plugin crashes the page"|Admin|Admin
Issue Status History|"Issue Status History. Display Issue Status history"|Quality|"Command,Team,Project,CommandSet,ServiceContract"
Submitted/Resolved Issues History|"Submitted/Resolved Issues History. Display the number of issues submitted/resolved in a period"|Roadmap|"Command,Team,Project,CommandSet,ServiceContract"
Tasks pivot table|"Tasks pivot table. Group tasks by adding multiple filters"|Activity|"Team,Project,Command,CommandSet,ServiceContract"
Time per status|"Time per status. Time allocation by status"|Roadmap|Task
Timetrack details|"Timetrack details. Display additional info on timetracks"|Admin|Admin
Timetrack list|"Timetrack list. List and edit timetracks"|Activity|"Task,Project,Team,User,Command,CommandSet,ServiceContract"
Timetracking analysis|"Timetracking analysis. Display the delay between the timetrack date and it's creation date"|Risk|"Team,Project"
User team list|"User team list. Display a history of all the teams for a given user"|Admin|Admin
WBS Export|"Export WBS to CSV file"|Roadmap|Command. Selling Price for the Period|"Selling Price for the Period. If you sell daily services with a specific price for each task,this plugin will give you the price of your batch of tasks over a given period of time. For this plugin,you need to add the ""CodevTT_DailyPrice"" customField to your mantis projects and set a value for each task."|Activity|"Task,Project,Team,User,Command,CommandSet,ServiceContract"

