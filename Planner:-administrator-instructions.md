# Welcome to the Planner administrator instructions!

## Deployment
This section covers the installation of the planner module.
### Installation
To install the planner module (mod_planner):
1. Unzip and copy the planner folder into Moodle's mod/ folder.
2. Go to Site administration > Notifications to install the report.
### Global configurations for the planner module
To access the global configuration for the planner module:
Go to *Site administration > Plugins > Activity Modules > Planner*
 
The global configurations for the planner module are as follows: 
* Upcoming email template - Email template for reminder emails of upcoming steps.
* Missed due date email template - Email template for reminder email of missed due date.
* Frequency of reminders - Frequency of reminders (X days).
* Deleted linked activity teacher email template - Email template of teacher for a deleted linked activity from planner.
* Deleted linked activity student email template - Email template of student for a deleted linked activity from planner.
* Changed date email template - Email template for change in date of linked activity.
The name, time allocation and description is set per step for the initial default 6 steps.
* Step X name - an initial default name set for typical work step, 6 in all.
* Step X time allocation - an initial default time period set for typical work step, 6 in all.
* Step X description - an initial default description set for typical work step, 6 in all.
### Activity specific planner settings
The planner activity instance settings only apply to individual planner instances and can be altered when creating or updating an individual planner instance.

The planner instance settings are as follows:
* Information on course page - select one of the following:
  * Show nothing.
  * Task number, title and due date.
  * Show all (task number, title, due date and step description).
* Select activity - Choose an assignment or quiz for the planner.
* Template - Choose a template to use for the planner.
* Template information - The information of the selected template.
* Save as new template - The optional button, to save as a new template, for sharing.
## Cron and Scheduled tasks
The planner's processes, such as calculating steps, and scheduled tasks execution is based on the assumption that your Moodle site is configured with regularly running cron, as always recommended by Moodle HQ for production sites.

However, if you are using the planner module on a test site, this may not be the case. Instead, you may have to manually run cron to trigger the different stages of the processes.

To view the Planner scheduled tasks: 
Go to *Site administration > Server > Tasks > Scheduled tasks*.
* Email reminder to student for upcoming and missed step for planner module (\mod_planner\task\cron_task).
* Email reminder to teacher for date change in activity (\mod_planner\task\cron_task_datechange).
* Email reminder to teacher and student for deleted linked activity (\mod_planner\task\cron_task_deletedactivity).
### Scheduled tasks and timings
The default timing setting for each planner scheduled task is set to run every 24 hours. We recommend keeping this setting.

## Event Observers
The planner module has a number of event listeners, for relevant events such as the step changed to completed or pending and start date being updated for steps.

| Event name | Education level | Query type | Affected table |
| ----------- | ----------- | ----------- | ----------- |
| Step completed \mod_planner\event\step_completed | Participating | Read | planner_userstep |
| Step pending \mod_planner\event\step_pending | Participating | Read | planner_userstep |
| Start date updated for steps \mod_planner\event\step_updated | Participating | Read | planner_userstep |

## Capabilities
The Planner module capabilities are used in site, course and module contexts.
| Capability name | Manager | Teacher | Student | Auth user |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Add a new Planner mod/planner:addinstance | Allow | Allow |  |  |
| Manage planner activities mod/planner:manageplanner | Allow | Allow |  |  |
| Manage planner activities mod/planner:manageplanner | Allow | Allow |  |  |
| Manage planner activities mod/planner:manageplanner | Allow | Allow |  |  |

Access to any given planner activity is controlled by capabilities and users must have the correct capabilities in the correct context.
* 'mod/planner:addinstance' capability - Add a new planner.
* 'mod/planner:manageplanner' capability - Manage planner activities.
* 'mod/planner:managetemplates' capability - Manage planner templates.
* 'mod/planner:view' capability - View a planner activity instance.
## Support and FAQs
We are planning to add a support and FAQs section shortly.

