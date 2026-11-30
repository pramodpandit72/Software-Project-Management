# Software Project Management

# Resource Allocation, Monitoring and Control

Resource Allocation, Monitoring and Control are important parts of software project management.

They help the project manager ensure that:

* The right resources are available.
* Resources are used efficiently.
* Project work is progressing according to the plan.
* Cost and time are controlled.
* Problems are identified early.
* Changes are properly managed.

---

# 1. Resource Allocation – Introduction

**Resource allocation** is the process of assigning available resources to different project activities.

Resources may include:

* People
* Money
* Time
* Hardware
* Software
* Network
* Infrastructure

The main purpose is to ensure that the **right resource is assigned to the right task at the right time**.

### Example

Suppose a software project needs:

* 4 developers
* 2 testers
* 1 database administrator
* 1 project manager

The project manager allocates these resources to different activities such as:

* Requirement analysis
* Design
* Coding
* Testing
* Deployment

## Objectives of Resource Allocation

* Use resources efficiently.
* Avoid resource wastage.
* Avoid overloading employees.
* Complete tasks on time.
* Control project cost.
* Improve productivity.
* Ensure resources are available when needed.

---

# 2. Identifying Resource Requirements

Before allocating resources, the project manager must identify **what resources are required and how many are required**.

## Types of Resource Requirements

### 1. Human Resources

People required for the project.

Examples:

* Project manager
* Software developers
* Testers
* Business analysts
* Database administrators
* UI/UX designers
* DevOps engineers

### 2. Hardware Resources

Examples:

* Computers
* Servers
* Network devices
* Storage systems

### 3. Software Resources

Examples:

* Operating systems
* IDEs
* Databases
* Testing tools
* Cloud platforms
* Development frameworks

### 4. Financial Resources

Money required for:

* Salaries
* Hardware
* Software licenses
* Cloud services
* Training
* Other expenses

### 5. Time

The amount of time required to complete each activity.

## Steps to Identify Resources

1. Identify project activities.
2. Determine the resources required for each activity.
3. Estimate the quantity of each resource.
4. Check resource availability.
5. Identify resource gaps.
6. Plan how to obtain missing resources.

---

# 3. Scheduling Resources

**Resource scheduling** means deciding **when and for how long each resource will be used**.

It connects project activities with available resources.

### Example

| Activity             | Resource           | Duration |
| -------------------- | ------------------ | -------: |
| Requirement Analysis | Business Analyst   |  10 days |
| System Design        | Software Architect |  15 days |
| Coding               | Developers         |  30 days |
| Testing              | Testers            |  15 days |
| Deployment           | DevOps Engineer    |   5 days |

## Importance of Resource Scheduling

It helps to:

* Avoid resource conflicts.
* Prevent employee overloading.
* Ensure resources are available when required.
* Reduce idle time.
* Improve project scheduling.
* Control project cost.

---

# 4. Resource Allocation

After identifying and scheduling resources, the project manager assigns them to project activities.

### Example

Suppose there are 5 developers:

* Developer 1 → Login module
* Developer 2 → Payment module
* Developer 3 → Product module
* Developer 4 → Database
* Developer 5 → API development

The allocation should consider:

* Skills
* Experience
* Availability
* Workload
* Task complexity

## Good Resource Allocation

Good resource allocation means:

> **Right person + Right task + Right time + Right amount of resources**

## Problems in Resource Allocation

Poor allocation can cause:

* Resource conflicts
* Employee overload
* Project delays
* Increased cost
* Low productivity
* Poor quality

---

# 5. Publishing the Resource and Cost Schedule

A **resource and cost schedule** shows the planned resources and expected costs for different project activities.

It is shared with relevant stakeholders so that everyone understands:

* Who is working on what
* When resources are required
* How much each activity is expected to cost
* When resources will be released

## Example

| Activity     | Resources    | Planned Time | Estimated Cost |
| ------------ | ------------ | -----------: | -------------: |
| Requirements | 2 analysts   |      10 days |      ₹1,00,000 |
| Design       | 2 designers  |      15 days |      ₹1,50,000 |
| Coding       | 5 developers |      30 days |      ₹5,00,000 |
| Testing      | 2 testers    |      15 days |      ₹1,20,000 |

The schedule should be updated when important changes occur.

---

# 6. Scheduling Sequence

**Scheduling sequence** means determining the order in which project activities should be performed.

Some activities can start only after other activities are completed.

### Example

```text
Requirements
     ↓
System Design
     ↓
Coding
     ↓
Testing
     ↓
Deployment
```

Testing normally depends on having software available to test.

## Types of Task Relationships

### 1. Finish-to-Start

One task must finish before another task starts.

Example:

> Design → Coding

### 2. Start-to-Start

Two activities can start at approximately the same time.

Example:

> UI development and database design

### 3. Finish-to-Finish

Two activities are planned to finish together.

### 4. Start-to-Finish

One activity must start before another activity can finish.

This relationship is less common.

## Importance

Scheduling sequence helps:

* Identify dependencies.
* Find the correct order of activities.
* Avoid unnecessary delays.
* Prepare realistic schedules.
* Identify critical activities.

---

# 7. Creating Frameworks

A **project management framework** provides a structured way to plan, organize, monitor, and control project activities.

A framework defines:

* What needs to be monitored
* How information will be collected
* How progress will be measured
* Who will receive reports
* How changes will be controlled
* How project performance will be evaluated

## Basic Monitoring Framework

```text
Project Plan
     ↓
Data Collection
     ↓
Progress Measurement
     ↓
Comparison with Plan
     ↓
Status Reporting
     ↓
Corrective Action
     ↓
Updated Project Plan
```

## Benefits

A proper framework:

* Provides consistency.
* Improves project visibility.
* Helps identify problems early.
* Supports decision-making.
* Improves communication.
* Helps control time and cost.

---

# 8. Data Collection

**Data collection** means gathering information about the actual performance of the project.

The project manager collects information about:

* Tasks completed
* Tasks in progress
* Tasks delayed
* Actual hours worked
* Actual cost
* Defects
* Resource usage
* Milestones completed
* Risks
* Changes

## Sources of Project Data

Data can be collected from:

* Project management tools
* Timesheets
* Version control systems
* Issue tracking systems
* Testing systems
* Financial records
* Team meetings
* Status reports

## Importance

Accurate data helps the project manager compare:

> **Planned Performance vs Actual Performance**

Without accurate data, effective project control is difficult.

---

# 9. Visualizing Progress

**Progress visualization** means presenting project information in an easy-to-understand visual form.

Common methods include:

* Gantt charts
* Progress bars
* Burn-down charts
* Burn-up charts
* Dashboards
* Pie charts
* Tables
* Milestone charts

## Example

A project dashboard may show:

```text
Overall Progress: 70%

Requirements  ██████████ 100%
Design        ██████████ 100%
Development   ███████░░░  70%
Testing       ████░░░░░░  40%
Deployment    ░░░░░░░░░░   0%
```

Visual progress makes it easier to identify:

* Delays
* Completed work
* Remaining work
* Cost problems
* Resource problems

---

# 10. Status Reports

A **status report** provides information about the current condition and progress of a project.

It is usually prepared regularly, such as:

* Daily
* Weekly
* Monthly

## Main Contents of a Status Report

### 1. Project Progress

What has been completed?

### 2. Current Activities

What work is currently being performed?

### 3. Planned Activities

What work is planned next?

### 4. Schedule Status

Is the project on time or delayed?

### 5. Cost Status

Is spending within the budget?

### 6. Resource Status

Are required resources available?

### 7. Risks and Issues

What problems or risks currently exist?

### 8. Changes

What changes have been requested or approved?

### 9. Required Actions

What decisions or actions are needed?

## Example Status

> Project is currently 5% behind schedule because the payment module requires additional development. The team is working on corrective action.

---

# 11. Milestone Analysis

A **milestone** is an important point or event in a project.

Examples:

* Requirements completed
* Design approved
* Prototype completed
* Coding completed
* Testing completed
* Product released

**Milestone analysis** checks whether important project milestones have been completed according to the planned schedule.

## Example

| Milestone             | Planned Date | Actual Date | Status      |
| --------------------- | ------------ | ----------- | ----------- |
| Requirements Complete | 10 June      | 10 June     | Completed   |
| Design Complete       | 25 June      | 27 June     | Delayed     |
| Coding Complete       | 30 July      | —           | In Progress |
| Testing Complete      | 15 August    | —           | Not Started |

## Importance

Milestone analysis helps:

* Track major project achievements.
* Identify delays.
* Measure project progress.
* Communicate progress to management.
* Take corrective action.

---

# 12. Cost Monitoring

**Cost monitoring** means continuously checking the actual project spending against the planned budget.

The project manager compares:

> **Planned Cost vs Actual Cost**

## Example

Suppose the planned cost for development is:

> ₹5,00,000

Actual spending is:

> ₹5,50,000

Then the project has spent:

> ₹50,000 more than planned.

This difference must be investigated.

## Reasons for Cost Increase

* More development time
* Requirement changes
* Additional employees
* Technical problems
* Hardware costs
* Software licenses
* Rework
* Unexpected risks

## Importance

Cost monitoring helps:

* Prevent budget overruns.
* Identify cost problems early.
* Improve financial control.
* Support management decisions.
* Maintain project profitability.

---

# 13. Change Control

**Change control** is the process of managing changes to the project in a controlled manner.

Changes may affect:

* Scope
* Cost
* Schedule
* Resources
* Quality
* Design

### Example

A customer asks for a new payment method after development has started.

The project manager should not immediately add it.

The change should first be evaluated.

## Change Control Process

```text
Change Request
      ↓
Record the Change
      ↓
Analyze Impact
      ↓
Estimate Cost and Time
      ↓
Approve or Reject
      ↓
Implement Change
      ↓
Test the Change
      ↓
Update Documentation
```

## Impact Analysis

Before approving a change, consider:

* How much additional time is required?
* How much will it cost?
* Which resources are required?
* Will existing functionality be affected?
* Will the deadline change?
* Will quality be affected?

## Importance

Change control:

* Prevents uncontrolled scope changes.
* Controls cost.
* Controls schedule.
* Reduces project risks.
* Maintains project stability.

---

# 14. Cost – Direct and Indirect

Project costs can be divided into **direct costs** and **indirect costs**.

---

## 14.1 Direct Cost

A **direct cost** is a cost that can be directly associated with a particular project or activity.

### Examples

* Salary of developers working on the project
* Project-specific software license
* Project-specific hardware
* Cloud resources used specifically for the project
* Travel for a particular project
* Testing tools purchased for the project

### Example

If ₹5,00,000 is spent directly on developers for Project A, this is a direct project cost.

---

## 14.2 Indirect Cost

An **indirect cost** supports multiple projects or the organization as a whole and cannot be easily assigned to one specific project.

### Examples

* Office rent
* Electricity
* General administration
* HR department costs
* General IT infrastructure
* Office security
* General management expenses

### Example

If a company pays ₹5,00,000 monthly office rent and many projects use that office, the entire rent cannot normally be assigned to one project.

---

## Direct Cost vs Indirect Cost

| Direct Cost                            | Indirect Cost                                  |
| -------------------------------------- | ---------------------------------------------- |
| Directly related to a specific project | Supports multiple projects or the organization |
| Easy to identify                       | More difficult to assign                       |
| Project-specific salaries              | Office rent                                    |
| Project-specific software              | General administration                         |
| Project-specific hardware              | General infrastructure                         |

---

# 15. Earned Value Analysis

**Earned Value Analysis (EVA)** is a project management technique used to measure project performance by comparing planned work, completed work, and actual cost.

It helps answer:

* How much work was planned?
* How much work has actually been completed?
* How much money has been spent?

## Three Important Values

### 1. Planned Value (PV)

**Planned Value** is the budgeted value of the work that was planned to be completed by a particular date.

In simple words:

> PV = Value of work that should have been completed.

---

### 2. Earned Value (EV)

**Earned Value** is the budgeted value of the work that has actually been completed.

In simple words:

> EV = Value of work actually completed.

---

### 3. Actual Cost (AC)

**Actual Cost** is the actual amount of money spent on the work completed.

In simple words:

> AC = Actual money spent.

---

# 16. Earned Value Variances

## Schedule Variance (SV)

Schedule Variance shows whether the project is ahead of or behind schedule.

**Formula:**

> **SV = EV − PV**

### Interpretation

* SV > 0 → Ahead of schedule
* SV = 0 → On schedule
* SV < 0 → Behind schedule

### Example

Suppose:

* EV = ₹80,000
* PV = ₹1,00,000

Then:

> SV = ₹80,000 − ₹1,00,000
> SV = −₹20,000

Therefore, the project is **behind schedule**.

---

## Cost Variance (CV)

Cost Variance shows whether the project is under or over budget.

**Formula:**

> **CV = EV − AC**

### Interpretation

* CV > 0 → Under budget
* CV = 0 → On budget
* CV < 0 → Over budget

### Example

Suppose:

* EV = ₹80,000
* AC = ₹90,000

Then:

> CV = ₹80,000 − ₹90,000
> CV = −₹10,000

Therefore, the project is **over budget**.

---

# 17. Performance Ratio

Performance ratios are used to measure project efficiency.

The two important ratios in Earned Value Analysis are:

* Schedule Performance Index (SPI)
* Cost Performance Index (CPI)

---

## 17.1 Schedule Performance Index (SPI)

SPI measures schedule efficiency.

**Formula:**

> **SPI = EV / PV**

### Interpretation

* SPI > 1 → Ahead of schedule
* SPI = 1 → On schedule
* SPI < 1 → Behind schedule

### Example

If:

* EV = ₹80,000
* PV = ₹1,00,000

Then:

> SPI = ₹80,000 / ₹1,00,000
> SPI = 0.8

This means the project is **behind schedule**.

---

## 17.2 Cost Performance Index (CPI)

CPI measures cost efficiency.

**Formula:**

> **CPI = EV / AC**

### Interpretation

* CPI > 1 → Under budget
* CPI = 1 → On budget
* CPI < 1 → Over budget

### Example

If:

* EV = ₹80,000
* AC = ₹1,00,000

Then:

> CPI = ₹80,000 / ₹1,00,000
> CPI = 0.8

This means the project is **over budget**.

---

# 18. Earned Value Analysis – Quick Example

Suppose a project has:

* PV = ₹1,00,000
* EV = ₹80,000
* AC = ₹90,000

### Schedule Variance

> SV = EV − PV
> SV = ₹80,000 − ₹1,00,000
> **SV = −₹20,000**

Project is **behind schedule**.

### Cost Variance

> CV = EV − AC
> CV = ₹80,000 − ₹90,000
> **CV = −₹10,000**

Project is **over budget**.

### Schedule Performance Index

> SPI = EV / PV
> SPI = 80,000 / 1,00,000
> **SPI = 0.8**

Project is behind schedule.

### Cost Performance Index

> CPI = EV / AC
> CPI = 80,000 / 90,000
> **CPI ≈ 0.89**

Project is over budget.

---

# 19. AI in Monitoring

Artificial Intelligence can be used to improve project monitoring and control.

AI can analyze project data continuously and provide useful information about:

* Project progress
* Cost
* Schedule
* Risks
* Resources
* Team workload
* Quality
* Possible delays

AI is especially useful when projects generate large amounts of data from project management tools, code repositories, testing systems, and other sources.

---

# 20. AI for Real-Time Project Status Dashboards

An **AI-powered project dashboard** displays current project information and can automatically analyze the data.

Instead of only displaying raw data, AI can identify patterns and provide useful insights.

## Information Shown on the Dashboard

* Overall project progress
* Completed tasks
* Pending tasks
* Delayed tasks
* Budget usage
* Resource utilization
* Number of defects
* Risk status
* Milestone status
* Schedule performance

### Example

An AI dashboard may show:

```text
Project Progress: 72%

Schedule: ⚠ At Risk
Budget:    ✓ On Track
Testing:   ⚠ Delayed
Resources: ✓ Normal
Quality:   ⚠ Needs Attention
```

The dashboard can automatically highlight areas that need attention.

---

# 21. AI-Based Intelligent Notifications

AI can generate intelligent notifications when it detects unusual conditions or possible problems.

### Examples

> "Testing activities are 3 days behind schedule."

> "Development cost is increasing faster than planned."

> "Developer workload is above the planned capacity."

> "A milestone is likely to be delayed."

> "The number of software defects has increased significantly."

Instead of sending notifications for every small event, AI can prioritize important issues.

## Benefits

* Faster problem detection
* Reduced manual monitoring
* Better decision-making
* Early warning of risks
* Less information overload

---

# 22. AI for Progress Visualization

AI can convert project data into easy-to-understand visualizations.

It can automatically generate:

* Progress charts
* Trend graphs
* Gantt charts
* Burndown charts
* Resource utilization charts
* Cost trends
* Risk dashboards

AI can also identify trends.

### Example

If project progress has been decreasing for several weeks, AI may identify the trend and warn:

> "Based on current progress, the project may miss its planned delivery date."

This allows the project manager to take corrective action early.

---

# 23. Advantages of AI in Project Monitoring

AI can help project managers to:

* Monitor projects in real time.
* Identify delays early.
* Predict possible problems.
* Track costs automatically.
* Analyze resource usage.
* Generate intelligent alerts.
* Visualize project progress.
* Reduce manual reporting.
* Support faster decision-making.

---

# 24. Limitations of AI in Project Monitoring

AI should not completely replace project managers.

Some limitations are:

* AI depends on accurate project data.
* Poor data can produce incorrect results.
* AI predictions are not always correct.
* Human judgment is still required.
* Complex business situations may require human understanding.
* AI systems may require additional cost and infrastructure.

Therefore:

> **AI should support project managers by providing insights, while important decisions should remain under appropriate human supervision.**

---

# Quick Revision

## Resource Allocation

Assigning available resources to project activities.

## Resource Requirements

The people, money, hardware, software, time, and infrastructure required for the project.

## Resource Scheduling

Determining when and for how long resources will be used.

## Resource and Cost Schedule

A plan showing the resources required, their timing, and expected cost.

## Scheduling Sequence

Determining the order and dependencies of project activities.

## Project Framework

A structured method for planning, monitoring, measuring, and controlling project activities.

## Data Collection

Gathering information about actual project performance.

## Progress Visualization

Showing project progress using dashboards, charts, graphs, and other visual methods.

## Status Report

A regular report showing the current condition and progress of a project.

## Milestone Analysis

Checking whether important project milestones are completed on time.

## Cost Monitoring

Comparing planned project cost with actual spending.

## Change Control

A controlled process for evaluating, approving, and implementing project changes.

## Direct Cost

Cost directly related to a specific project.

**Example:** Project-specific developer salary.

## Indirect Cost

Cost that supports multiple projects or the organization.

**Example:** Office rent.

## Earned Value Analysis

A technique for comparing:

**Planned Value + Earned Value + Actual Cost**

### Important Formulas

**Schedule Variance:**

> SV = EV − PV

**Cost Variance:**

> CV = EV − AC

**Schedule Performance Index:**

> SPI = EV / PV

**Cost Performance Index:**

> CPI = EV / AC

### Interpretation

| Measure | Meaning           |
| ------- | ----------------- |
| SV > 0  | Ahead of schedule |
| SV < 0  | Behind schedule   |
| CV > 0  | Under budget      |
| CV < 0  | Over budget       |
| SPI > 1 | Ahead of schedule |
| SPI < 1 | Behind schedule   |
| CPI > 1 | Under budget      |
| CPI < 1 | Over budget       |

## AI in Monitoring

AI can be used for:

* Real-time project dashboards
* Intelligent notifications
* Progress visualization
* Delay prediction
* Cost monitoring
* Resource monitoring
* Risk alerts

### One-Line Memory Trick

> **Resources → Requirements → Schedule → Allocate → Cost Schedule → Sequence → Framework → Data → Visualize → Reports → Milestones → Cost → Change → EVM → Performance → AI Monitoring**
