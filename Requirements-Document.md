# Core User Requirements:
## Project View
	-Project description
	-Start/end date
	-Project progress
## Employee Attendance View
	-All employees with status (in attendance or not)
	-Toggle between ‘marking attendance’ and ‘viewing in-attendance employees’
		Employee Details and schedule view
			9am Project1 ---> 1pm Project2 --->
## Project CRUD view
	-Manager can create new projects with start dates, end dates, and min/max employees
## Employee CRUD view
	-Manager can create new employees
        -Manager can edit and delete employees
## Hour by Hour view 
        - Who is where at every hour of the day (GANTT chart)
	- Hover over pulls up gantt of employees/time
## Main Page View
        -Manager can sort employees with button that executes sorting algorithm and displays results

### Algorithm for sorting employees:
	-projects
		Start date/ end date
		Min employees
		Max employees
		One lead employee per project
                Total hours
		Priority
	-employees
		Is experienced 
		Available hours

# Optional Features:
-Authentication
-40 Hour time tracking limit (based on past employment)

# NOT Building: 
	-Hours tracker
