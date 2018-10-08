# Deliverables:
## 11/12:
###	Views:
		- Mock up all the front end Views (except gantt chart view)
###	Features:
		- GUI works with dummy data to show flow
		- Mocked endpoints (fake data)
###	Algorithm Progress:
		- Define model
		- Setup DB with all CRUD operations
		- Set up functioning endpoints with fake data in proper format
	
## 12/10:
### 	 Views:
		- Views are all connected to the backend
###	 Features:
		- Real data storage and CRUD operations
		- Gantt chart hour by hour view
		-Polished UI views (after user feedback)
###	 Algorithm Progress:
		- Implement algorithm to sort by employee characteristics and project’s specs
		- Connect real results to endpoints (instead of the fake data)
		- Make algorithm more complex (until deadline)

# Core User Requirements:
## Project View
	- Project description
	- Start/end date
	- Project progress
## Employee Attendance View
	- All employees with status (in attendance or not)
	- Toggle between ‘marking attendance’ and ‘viewing in-attendance employees’
		Employee Details and schedule view
			9am Project1 ---> 1pm Project2 --->
## Project CRUD view
	- Manager can create new projects with start dates, end dates, and min/max employees
## Employee CRUD view
	- Manager can create new employees
	- Manager can edit and delete employees
## Hour by Hour view 
	- Who is where at every hour of the day (GANTT chart)
	- Hover over pulls up GANTT of employees/time
## Main Page View
	- Manager can sort employees with button that executes sorting algorithm and displays results

### Algorithm for sorting employees:
	- Projects
		Start date/ end date
		Min employees
		Max employees
		Total hours
		Priority
	- Employees
		Is experienced 
		Available hours

# Optional Features:
	- Authentication
	- 40 Hour time tracking limit (based on past employment)
	- One lead employee per project for algorithm inclusion

# NOT Building: 
	- Hours tracker


