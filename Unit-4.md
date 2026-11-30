# Software Project Management

# Activity Planning

**Activity planning** is the process of identifying, organizing, scheduling, and controlling the activities required to complete a software project.

In simple words:

> Activity planning determines **what work has to be done, who will do it, when it will be done, and how different activities are related to each other.**

A good activity plan helps the project team complete the project within the planned **time, cost, and quality**.

---

# 1. Objectives of Activity Planning

The main objectives of activity planning are:

## 1.1 Identify All Activities

Identify all tasks required to complete the project.

Example:

* Requirement analysis
* System design
* Coding
* Testing
* Deployment

---

## 1.2 Define the Sequence of Activities

Determine the order in which activities should be performed.

For example:

> Requirements must be completed before detailed design can begin.

---

## 1.3 Estimate Activity Duration

Estimate how much time each activity will require.

Example:

* Requirements = 10 days
* Design = 15 days
* Coding = 30 days
* Testing = 20 days

---

## 1.4 Assign Resources

Determine who will perform each activity and what resources are required.

Resources may include:

* Developers
* Testers
* Hardware
* Software tools
* Budget

---

## 1.5 Prepare the Project Schedule

Create a schedule showing:

* Start date
* End date
* Duration
* Dependencies
* Milestones

---

## 1.6 Identify Critical Activities

Identify activities that can directly affect the overall project completion date.

---

## 1.7 Monitor and Control Progress

Compare actual progress with the planned schedule and take corrective action when necessary.

---

# 2. Project Schedule

A **project schedule** is a time-based plan that shows when project activities will start and finish.

It tells the project team:

* What needs to be done
* When it should be done
* Who will do it
* How long it should take
* Which activities depend on other activities

## Example

| Activity             | Duration | Start  | Finish |
| -------------------- | -------: | ------ | ------ |
| Requirement Analysis |  10 days | Day 1  | Day 10 |
| System Design        |  15 days | Day 11 | Day 25 |
| Coding               |  30 days | Day 26 | Day 55 |
| Testing              |  20 days | Day 56 | Day 75 |
| Deployment           |   5 days | Day 76 | Day 80 |

The project schedule shows that the planned project duration is **80 days** in this simple example.

---

# 3. Steps in Preparing a Project Schedule

## Step 1: Identify Activities

List all activities required for the project.

## Step 2: Determine Dependencies

Find out which activities must be completed before other activities can start.

## Step 3: Estimate Duration

Estimate the time required for each activity.

## Step 4: Assign Resources

Assign people and other resources to each activity.

## Step 5: Set Start and Finish Dates

Determine when each activity will begin and end.

## Step 6: Identify Milestones

Milestones are important points or achievements in the project.

Examples:

* Requirements approved
* Design completed
* First working version delivered
* Testing completed
* Final software delivered

## Step 7: Create the Schedule

The activities, dependencies, durations, resources, and milestones are combined into the project schedule.

## Step 8: Monitor the Schedule

The actual progress is compared with the planned schedule.

---

# 4. Managing the Task

**Task management** means organizing and controlling individual tasks required to complete the project.

A task is a small unit of work assigned to a person or team.

### Example

The activity "Develop Login Module" can be divided into:

* Design login screen
* Create database table
* Write login code
* Implement password validation
* Test login functionality

## Important Parts of Task Management

### 1. Define the Task

Clearly explain what needs to be done.

### 2. Assign Responsibility

Assign the task to a specific person or team.

### 3. Set Deadline

Specify when the task should be completed.

### 4. Define Dependencies

Identify tasks that must be completed first.

### 5. Monitor Progress

Check whether the task is:

* Not started
* In progress
* Completed
* Delayed

### 6. Resolve Problems

If a task is delayed, identify the reason and take corrective action.

---

# 5. Managing the Plan

A project plan is not something that is prepared once and then ignored.

The project manager must continuously **manage and update the plan**.

## Activities in Managing the Plan

### 5.1 Monitor Actual Progress

Compare actual work with planned work.

Example:

> Planned coding completion = Day 30
> Actual coding completion = Day 35

There is a 5-day delay.

---

### 5.2 Identify Variations

A variation is a difference between planned and actual performance.

Variations may occur in:

* Time
* Cost
* Scope
* Resources
* Quality

---

### 5.3 Take Corrective Action

If the project is behind schedule, corrective actions may include:

* Assigning additional resources
* Changing task priorities
* Reducing unnecessary activities
* Changing the schedule
* Improving processes

---

### 5.4 Update the Plan

The project plan should be updated when approved changes occur.

The updated plan should reflect the new:

* Activities
* Dates
* Resources
* Milestones
* Dependencies

---

### 5.5 Communicate Changes

All important plan changes should be communicated to:

* Project team
* Customers
* Management
* Other stakeholders

---

# 6. Network Planning Model

A **network planning model** represents project activities and their dependencies in the form of a network or diagram.

It helps the project manager understand:

* Activity sequence
* Dependencies
* Project duration
* Parallel activities
* Critical activities
* Critical path

Two common network planning techniques are:

* **CPM – Critical Path Method**
* **PERT – Program Evaluation and Review Technique**

---

# 7. Network Diagram

A network diagram represents the logical relationships between project activities.

Example:

```text
Start
  |
  A
  |
  B
 / \
C   D
 \ /
  E
  |
Finish
```

Here:

* A must be completed before B.
* B must be completed before C and D.
* C and D can be performed in parallel.
* E starts after both C and D are completed.

---

# 8. Activity Dependencies

A dependency means that one activity depends on another activity.

## 8.1 Finish-to-Start

The most common dependency.

The first activity must finish before the second activity starts.

Example:

> Testing cannot start until coding is completed.

---

## 8.2 Start-to-Start

One activity cannot start until another activity starts.

Example:

> Development documentation may begin when development begins.

---

## 8.3 Finish-to-Finish

One activity cannot finish until another activity finishes.

Example:

> Final documentation may need to finish when final testing is completed.

---

## 8.4 Start-to-Finish

A less common dependency where one activity cannot finish until another activity starts.

---

# 9. Time Dimension

The **time dimension** deals with the time required to perform project activities and complete the entire project.

It includes:

* Activity duration
* Start dates
* Finish dates
* Dependencies
* Deadlines
* Milestones
* Project duration

## Activity Duration

Activity duration is the amount of time required to complete an activity.

Example:

> Coding = 20 working days

---

# 10. Early Start and Early Finish

In network planning, two important concepts are:

### Early Start (ES)

The earliest time at which an activity can start.

### Early Finish (EF)

The earliest time at which an activity can finish.

Basic relationship:

> **EF = ES + Duration**

For example:

If:

* ES = Day 5
* Duration = 10 days

Then:

> EF = Day 15

---

# 11. Late Start and Late Finish

### Late Start (LS)

The latest time an activity can start without delaying the project.

### Late Finish (LF)

The latest time an activity can finish without delaying the project.

These values are useful for identifying activities that have flexibility and activities that cannot be delayed.

---

# 12. Float or Slack

**Float** or **slack** is the amount of time an activity can be delayed without delaying the overall project.

### Formula

> **Float = Late Start − Early Start**

or

> **Float = Late Finish − Early Finish**

### Example

If:

* Early Start = Day 10
* Late Start = Day 13

Then:

> Float = 13 − 10 = 3 days

The activity can be delayed by 3 days without affecting the overall project completion date.

---

# 13. Identifying the Critical Path

The **critical path** is the longest sequence of dependent activities in a project network.

It determines the **minimum time required to complete the project**.

### Important Point

> Any delay in a critical path activity can delay the entire project if no corrective action is taken.

Critical path activities normally have:

> **Zero float**

---

# 14. Example of Critical Path

Suppose a project has the following activities:

```text
Path 1:
A → B → D
5 + 10 + 15 = 30 days

Path 2:
A → C → D
5 + 8 + 15 = 28 days
```

Therefore:

* Path 1 = 30 days
* Path 2 = 28 days

The **critical path is A → B → D** because it is the longest path.

### Project Duration

> **30 days**

---

# 15. Steps to Identify the Critical Path

### Step 1: List All Activities

Identify all project activities.

### Step 2: Identify Dependencies

Determine which activities depend on others.

### Step 3: Estimate Duration

Determine the duration of each activity.

### Step 4: Draw the Network

Represent the activities and dependencies in a network diagram.

### Step 5: Calculate Path Durations

Calculate the total duration of each possible path.

### Step 6: Find the Longest Path

The longest path is the critical path.

### Step 7: Identify Zero-Float Activities

Activities with zero float are generally critical activities.

---

# 16. Importance of Critical Path

Critical path analysis helps the project manager to:

* Determine minimum project duration
* Identify activities that need close monitoring
* Understand the effect of delays
* Allocate resources effectively
* Focus attention on critical activities
* Take corrective action early

---

# 17. Managing Change

Software projects frequently experience changes.

Changes may occur in:

* Requirements
* Technology
* Schedule
* Budget
* Resources
* Business objectives
* Regulations

**Change management** is the process of controlling and managing these changes in a systematic way.

---

# 18. Reasons for Project Change

Common reasons include:

### 1. Customer Requirements

Customers may request new features.

### 2. Business Changes

The organization's business strategy may change.

### 3. Technology Changes

A new technology may become available.

### 4. Legal or Regulatory Changes

New laws or regulations may require changes.

### 5. Technical Problems

A planned solution may not work as expected.

### 6. Market Changes

Customer needs or market conditions may change.

---

# 19. Change Management Process

## Step 1: Identify the Change

Clearly describe what needs to be changed.

## Step 2: Analyze the Impact

Determine how the change will affect:

* Scope
* Cost
* Schedule
* Resources
* Quality
* Risks

## Step 3: Evaluate the Change

Determine whether the change is necessary and beneficial.

## Step 4: Approve or Reject

The appropriate authority decides whether to implement the change.

## Step 5: Update the Plan

If approved, update:

* Schedule
* Budget
* Scope
* Resources
* Milestones

## Step 6: Implement the Change

The project team performs the required work.

## Step 7: Monitor the Result

Check whether the change produced the expected result.

---

# 20. Change Control

**Change control** ensures that project changes are not made randomly.

Every significant change should be:

* Requested
* Documented
* Analyzed
* Approved or rejected
* Implemented
* Monitored

### Why Change Control is Important

Without change control, the project can suffer from:

* Scope creep
* Cost increases
* Schedule delays
* Resource problems
* Quality problems

---

# 21. Readjusting Goals and Milestones

Sometimes the original project goals or milestones become unrealistic because of changes in the project.

**Readjusting goals and milestones** means reviewing and modifying them when necessary while keeping the overall project objectives under control.

## Reasons for Readjustment

Goals or milestones may need to be changed because of:

* Major requirement changes
* Technical difficulties
* Resource shortages
* Budget changes
* Unexpected risks
* Schedule delays
* Changes in business priorities
* External or regulatory changes

---

# 22. Readjusting Project Goals

When a goal needs to be changed, the project manager should:

### 1. Understand the Reason

Find out why the original goal is no longer practical.

### 2. Analyze the Impact

Determine the effect on:

* Scope
* Time
* Cost
* Quality
* Resources
* Risks

### 3. Discuss with Stakeholders

Talk to:

* Customer
* Project team
* Management
* Other stakeholders

### 4. Define a New Goal

The revised goal should still be clear and measurable.

### 5. Obtain Approval

The revised goal should be formally approved.

### 6. Update the Project Plan

Update the schedule, resources, budget, and other project documents.

---

# 23. Readjusting Milestones

A **milestone** is an important point or achievement in a project.

Examples:

* Requirements completed
* Design approved
* Prototype completed
* First release completed
* Testing completed
* Final delivery

If an activity is delayed, its related milestone may also need to be moved.

### Example

Original milestone:

> "Complete system testing by 30 June."

Due to unexpected technical problems, testing will require additional time.

The new milestone may become:

> "Complete system testing by 15 July."

The change should be analyzed and approved rather than simply changing the date without considering its effect.

---

# 24. Activity Planning Process – Complete Flow

The overall activity planning process can be represented as:

```text
Define Project Objectives
          ↓
Identify Activities
          ↓
Break Activities into Tasks
          ↓
Identify Dependencies
          ↓
Estimate Duration
          ↓
Allocate Resources
          ↓
Create Network Plan
          ↓
Prepare Project Schedule
          ↓
Identify Critical Path
          ↓
Set Milestones
          ↓
Monitor Progress
          ↓
Manage Changes
          ↓
Readjust Goals and Milestones
          ↓
Update Project Plan
```

---

# Quick Revision

## Activity Planning

> Identifying, organizing, scheduling, and controlling activities required to complete a project.

## Objectives

* Identify activities
* Determine activity sequence
* Estimate duration
* Allocate resources
* Prepare schedule
* Identify critical activities
* Monitor progress

## Project Schedule

A time-based plan showing the start, finish, duration, dependencies, and milestones of project activities.

## Task Management

Managing individual units of project work by defining, assigning, scheduling, and monitoring tasks.

## Managing the Plan

Continuously monitoring actual progress, identifying variations, taking corrective actions, and updating the project plan.

## Network Planning Model

A network representation of project activities and their dependencies.

Common techniques:

* **CPM – Critical Path Method**
* **PERT – Program Evaluation and Review Technique**

## Time Dimension

Deals with:

* Duration
* Start dates
* Finish dates
* Dependencies
* Deadlines
* Milestones
* Project duration

## Float

> **Float = Late Start − Early Start**

It represents how long an activity can be delayed without delaying the project.

## Critical Path

> The longest sequence of dependent activities in the project network.

Critical path activities generally have **zero float**.

## Managing Change

A systematic process of identifying, analyzing, approving, implementing, and monitoring project changes.

## Readjusting Goals and Milestones

Reviewing and changing project goals or milestone dates when major changes make the original plan unrealistic.

---

# One-Line Memory Trick

> **Objectives → Tasks → Dependencies → Duration → Resources → Network → Schedule → Critical Path → Monitor → Change → Readjust**





# Software Project Management

# Risk Management

Risk management is one of the most important activities in software project management.

Software projects involve uncertainty. A project may face problems related to technology, people, cost, schedule, requirements, security, or external factors.

**Risk management** is the systematic process of identifying, analyzing, planning for, monitoring, and controlling risks that may affect a project.

### Simple Definition

> **Risk management is the process of identifying possible problems before they happen and taking suitable actions to reduce their negative effects.**

---

# 1. Introduction to Risk

A **risk** is an uncertain event or condition that, if it occurs, can have a negative effect on a software project.

A risk has two important characteristics:

1. **Probability** – The likelihood that the risk will occur.
2. **Impact** – The amount of damage caused if the risk occurs.

### Example

Suppose a project depends on a particular software developer.

There is a possibility that the developer may leave the organization.

* Probability = Medium
* Impact = High

Therefore, this is an important project risk.

---

# 2. Risk vs Problem

Risk and problem are not the same.

| Risk                         | Problem                    |
| ---------------------------- | -------------------------- |
| May happen in the future     | Has already happened       |
| Uncertain                    | Certain/current            |
| Requires preventive planning | Requires corrective action |
| Example: Developer may leave | Developer has already left |

### Example

> "The server may fail during testing."

This is a **risk**.

> "The server has failed."

This is a **problem**.

---

# 3. Risk Exposure

**Risk exposure** represents the potential effect of a risk by considering its probability and impact.

A simple formula is:

> **Risk Exposure = Probability × Impact**

### Example

Suppose:

* Probability = 0.3
* Financial impact = ₹10 lakh

Then:

> Risk Exposure = 0.3 × ₹10 lakh
> **Risk Exposure = ₹3 lakh**

Risk exposure helps the project manager prioritize risks.

---

# 4. Categories of Risk

Software project risks can be divided into different categories.

The major categories are:

1. Project Risks
2. Technical Risks
3. Business Risks
4. People Risks
5. Requirement Risks
6. Schedule Risks
7. Cost Risks
8. External Risks
9. Security Risks

---

# 5. Project Risks

**Project risks** are risks that directly affect the management and execution of the project.

Examples:

* Poor planning
* Incorrect estimation
* Resource shortages
* Schedule delays
* Poor communication
* Lack of management support

### Example

If the project manager underestimates the required development effort, the project may be delayed.

---

# 6. Technical Risks

**Technical risks** are related to technology, architecture, tools, software, or technical implementation.

Examples:

* New technology does not work as expected
* Integration problems
* Performance problems
* Database failure
* Technical complexity
* Incompatible software
* Scalability problems

### Example

A project may depend on a new framework that the team has never used before.

This creates technical uncertainty.

---

# 7. Business Risks

**Business risks** are risks that affect the business value or commercial success of the project.

Examples:

* Market demand decreases
* Competitor releases a better product
* Project does not provide expected benefits
* Business priorities change
* Product becomes financially unviable

---

# 8. People Risks

People are very important in software projects.

People risks may include:

* Skilled employee leaving
* Lack of required skills
* Poor teamwork
* Communication problems
* Low motivation
* Staff shortages
* Conflicts between team members

### Example

If the only database expert leaves the project, development may be delayed.

---

# 9. Requirement Risks

Requirement risks occur when software requirements are:

* Unclear
* Incomplete
* Incorrect
* Changing frequently
* Conflicting

### Example

A customer continuously adds new features after development has started.

This can increase:

* Cost
* Effort
* Schedule
* Complexity

---

# 10. Schedule Risks

Schedule risk is the possibility that the project will not be completed within the planned time.

Causes include:

* Poor estimation
* Requirement changes
* Technical problems
* Staff shortages
* Dependency delays
* Unexpected rework

### Example

If testing takes twice as long as planned, the final delivery may be delayed.

---

# 11. Cost Risks

Cost risk occurs when the actual project cost becomes greater than the planned cost.

Causes include:

* Incorrect estimation
* Additional resources
* Requirement changes
* Technology problems
* Schedule delays
* Increased infrastructure costs

---

# 12. External Risks

External risks come from outside the project organization.

Examples:

* Government regulations
* Vendor problems
* Economic changes
* Natural disasters
* Changes in market conditions
* Third-party service failure

The project team usually has limited control over external risks.

---

# 13. Security Risks

Security risks can affect the confidentiality, integrity, or availability of software and data.

Examples:

* Data breach
* Unauthorized access
* Malware
* Weak passwords
* Software vulnerabilities
* Privacy violations

Security risks are especially important for:

* Banking systems
* Healthcare systems
* Government systems
* E-commerce systems

---

# 14. Dealing with Risk

Once risks are identified, the project team must decide how to deal with them.

The main risk response strategies are:

1. Avoid
2. Reduce / Mitigate
3. Transfer
4. Accept

---

# 15. Risk Avoidance

**Risk avoidance** means changing the project plan so that the risk is completely avoided.

### Example

A project plans to use a new technology that has never been tested by the team.

If the technology is considered too risky, the team may use a proven technology instead.

---

# 16. Risk Reduction / Mitigation

**Risk mitigation** means taking actions to reduce the probability or impact of a risk.

### Example

Risk:

> Important developer may leave the project.

Mitigation:

* Share knowledge among team members
* Maintain documentation
* Train backup developers
* Avoid dependency on one person

---

# 17. Risk Transfer

**Risk transfer** means transferring responsibility for a risk to another party.

### Example

A company may outsource server management to a specialized cloud provider.

The organization transfers some infrastructure-related responsibility to the provider.

Insurance and contracts can also be used to transfer certain financial or operational risks.

---

# 18. Risk Acceptance

Sometimes a risk cannot be avoided economically or practically.

In such cases, the organization may accept the risk.

There are two types:

### Passive Acceptance

No specific action is taken.

### Active Acceptance

A contingency plan or reserve is prepared in case the risk occurs.

### Example

A project may accept the small risk of a minor delay and keep some extra time in the schedule.

---

# 19. Risk Identification

**Risk identification** is the process of finding and documenting possible risks that may affect the project.

Risk identification should begin early and continue throughout the project.

## Common Risk Identification Techniques

### 1. Brainstorming

Project team members discuss possible risks.

### 2. Expert Judgment

Experienced professionals identify risks based on their knowledge.

### 3. Checklists

A list of common risks from previous projects is used.

### 4. Interviews

Stakeholders and team members are interviewed to identify possible risks.

### 5. Historical Data

Risks from previous similar projects are analyzed.

### 6. SWOT Analysis

SWOT stands for:

* Strengths
* Weaknesses
* Opportunities
* Threats

Threats and weaknesses can help identify risks.

---

# 20. Risk Register

A **risk register** is a document used to record and monitor identified risks.

Example:

| Risk                | Probability | Impact | Risk Level | Response               |
| ------------------- | ----------- | ------ | ---------- | ---------------------- |
| Developer leaves    | Medium      | High   | High       | Train backup developer |
| Requirement changes | High        | High   | High       | Change control         |
| Server failure      | Low         | High   | Medium     | Backup server          |
| Minor UI delay      | Medium      | Low    | Low        | Monitor                |

The risk register should be updated throughout the project.

---

# 21. Risk Assessment

**Risk assessment** is the process of evaluating the probability and impact of identified risks.

The main questions are:

1. How likely is the risk to occur?
2. How serious will its effect be?

---

# 22. Qualitative Risk Assessment

Qualitative assessment uses categories such as:

* Low
* Medium
* High

### Example

| Risk             | Probability | Impact | Overall |
| ---------------- | ----------- | ------ | ------- |
| Developer leaves | High        | High   | High    |
| Minor UI issue   | Medium      | Low    | Low     |
| Database failure | Low         | High   | Medium  |

This method is simple and useful for prioritizing risks.

---

# 23. Quantitative Risk Assessment

Quantitative risk assessment uses numerical values.

For example:

> **Risk Exposure = Probability × Impact**

Suppose:

* Probability = 0.2
* Impact = ₹5 lakh

Then:

> Risk Exposure = 0.2 × ₹5 lakh
> **= ₹1 lakh**

This can help management understand the expected financial effect of risks.

---

# 24. Risk Planning

**Risk planning** means deciding what actions should be taken for identified risks.

For each important risk, the project manager should define:

* Risk description
* Probability
* Impact
* Risk owner
* Response strategy
* Contingency plan
* Monitoring method

---

# 25. Risk Response Plan

A risk response plan explains what should be done if a risk occurs.

### Example

**Risk:** Key developer leaves.

**Prevention:**

* Documentation
* Knowledge sharing
* Cross-training

**Contingency:**

* Assign backup developer
* Hire temporary specialist

---

# 26. Risk Contingency Plan

A **contingency plan** is a predefined action plan that is executed when a risk occurs.

### Example

Risk:

> Main server fails.

Contingency plan:

1. Switch to backup server.
2. Restore latest database backup.
3. Inform users.
4. Repair the main server.
5. Monitor system performance.

---

# 27. Risk Management

**Risk management** is the complete process of managing risks throughout the project.

It includes:

```text id="t0b4gj"
Risk Identification
        ↓
Risk Assessment
        ↓
Risk Planning
        ↓
Risk Response
        ↓
Risk Monitoring
        ↓
Risk Control
```

Risk management is a continuous activity.

---

# 28. Risk Monitoring and Control

Risks should be monitored throughout the project because:

* New risks may appear.
* Existing risks may become more serious.
* Some risks may disappear.
* Probability may change.
* Impact may change.

The project manager should regularly review the risk register.

---

# 29. Evaluating Risk to the Schedule

Some risks directly affect the project schedule.

Examples:

* Developer shortage
* Requirement changes
* Technical problems
* Testing delays
* Vendor delays
* Integration problems

The project manager must estimate how much each risk could delay the project.

---

# 30. Schedule Risk Exposure

A simple approach is:

> **Schedule Risk Exposure = Probability × Possible Delay**

### Example

Suppose:

* Probability of a technical problem = 0.4
* Possible delay = 10 days

Then:

> Schedule Risk Exposure = 0.4 × 10
> **= 4 days**

This means the expected schedule impact is approximately 4 days.

This value can help the manager prioritize schedule risks.

---

# 31. Risk Adjusted Schedule

A project schedule can be adjusted by considering the expected effects of risks.

### Example

Suppose:

* Planned project duration = 100 days
* Expected risk-related delay = 8 days

Then a simple risk-adjusted planning estimate could be:

> **Risk-adjusted duration = 100 + 8 = 108 days**

This does not mean the project will definitely take 108 days. It is an estimate that considers expected risk effects.

---

# 32. Applying the PERT Technique

**PERT** stands for:

> **Program Evaluation and Review Technique**

PERT is a project scheduling technique used when activity durations are uncertain.

Instead of using only one duration estimate, PERT uses three estimates:

1. Optimistic Time (O)
2. Most Likely Time (M)
3. Pessimistic Time (P)

---

# 33. Three PERT Time Estimates

## 33.1 Optimistic Time (O)

The shortest reasonable time required when everything goes well.

## 33.2 Most Likely Time (M)

The time expected under normal conditions.

## 33.3 Pessimistic Time (P)

The longest reasonable time when major problems occur.

---

# 34. PERT Expected Time

The standard PERT expected time formula is:

> **TE = (O + 4M + P) / 6**

Where:

* TE = Expected Time
* O = Optimistic Time
* M = Most Likely Time
* P = Pessimistic Time

The most likely estimate is given four times the weight of the optimistic and pessimistic estimates.

---

# 35. PERT Example

Suppose an activity has:

* Optimistic time = 4 days
* Most likely time = 6 days
* Pessimistic time = 10 days

Using the formula:

> TE = (O + 4M + P) / 6

> TE = (4 + 4(6) + 10) / 6

> TE = (4 + 24 + 10) / 6

> TE = 38 / 6

> **TE ≈ 6.33 days**

Therefore, the expected duration is approximately **6.33 days**.

---

# 36. PERT Variance

PERT can also be used to measure uncertainty.

The standard deviation is:

> **SD = (P − O) / 6**

Variance is:

> **Variance = [(P − O) / 6]²**

### Example

Using:

* O = 4
* P = 10

Standard deviation:

> SD = (10 − 4) / 6
> **SD = 1 day**

Variance:

> Variance = 1²
> **Variance = 1**

A larger variance indicates greater uncertainty in the activity duration.

---

# 37. PERT and Risk Management

PERT is useful for risk management because it considers uncertainty in activity durations.

It helps the project manager:

* Estimate expected activity time
* Understand schedule uncertainty
* Identify activities with high uncertainty
* Prepare more realistic schedules
* Analyze possible delays

---

# 38. Risk Adjusted Portfolio Performance (RAPP)

**Risk Adjusted Portfolio Performance (RAPP)** is a way of evaluating the performance of a portfolio while considering the risks taken.

In a software/project portfolio, an organization may have many projects.

For example:

* Project A – Low risk, moderate return
* Project B – Medium risk, high return
* Project C – High risk, very high expected return

Simply comparing expected returns is not enough.

The risk associated with each project should also be considered.

### Basic Idea

> **RAPP evaluates portfolio performance by considering both return and risk.**

A portfolio with high returns but extremely high risk may not be better than a portfolio with slightly lower returns and much lower risk.

---

# 39. Importance of RAPP in Project Management

Organizations often have limited:

* Money
* Employees
* Time
* Infrastructure

Therefore, they must select projects carefully.

RAPP helps management:

* Compare project portfolios
* Consider risk along with expected return
* Make better investment decisions
* Balance risk and reward
* Improve resource allocation

---

# 40. Portfolio Management

A **project portfolio** is a collection of projects and programmes managed together to achieve organizational objectives.

Example:

A software company may have:

```text id="e9r7qy"
Project Portfolio
       |
       +-- Banking Application
       |
       +-- E-Commerce Platform
       |
       +-- Mobile Application
       |
       +-- AI Product
       |
       +-- Cloud Migration
```

The company has to decide how much money and resources should be allocated to each project.

---

# 41. Portfolio Optimisation

**Portfolio optimisation** means selecting and allocating resources among projects in a way that provides the best overall combination of:

* Expected benefits
* Risk
* Cost
* Strategic value
* Resource usage

The objective is not necessarily to select the project with the highest individual return.

Instead, the goal is to create the **best overall portfolio**.

---

# 42. Example of Portfolio Optimisation

Suppose an organization has three projects:

| Project | Expected Benefit | Risk   |     Cost |
| ------- | ---------------: | ------ | -------: |
| A       |         ₹20 lakh | Low    |  ₹8 lakh |
| B       |         ₹35 lakh | High   | ₹15 lakh |
| C       |         ₹25 lakh | Medium | ₹10 lakh |

The organization has a limited budget.

It may choose:

> Project A + Project C

instead of:

> Project B alone

because A + C may provide a better balance of benefit and risk.

---

# 43. Portfolio Diversification

**Portfolio diversification** means spreading investments or resources across different projects instead of depending heavily on one project or one type of project.

### Example

Instead of investing the entire software budget in one high-risk AI project, an organization may invest in:

* One low-risk maintenance project
* One medium-risk product project
* One high-risk innovation project

This reduces dependence on a single project.

---

# 44. Why Diversification Reduces Risk

Different projects may be affected by different risks.

For example:

* A market risk may affect an e-commerce project.
* A technical risk may affect an AI project.
* A regulatory risk may affect a banking project.

If all projects face exactly the same risk, diversification provides less protection.

Therefore:

> **A diversified portfolio combines projects with different risk characteristics.**

---

# 45. Portfolio Optimisation and Diversification 2.0

Modern portfolio management can use data, analytics, and AI to improve project selection and diversification.

**Portfolio Optimisation and Diversification 2.0** can be understood as a more advanced approach where project portfolio decisions use:

* Real-time project data
* Risk analytics
* Predictive analytics
* AI and machine learning
* Scenario analysis
* Automated monitoring
* Dynamic resource allocation

Instead of evaluating the portfolio only once, the organization can continuously monitor projects and adjust the portfolio.

---

# 46. AI and Portfolio Optimisation

AI can help analyze:

* Project performance
* Expected benefits
* Cost
* Risk
* Resource availability
* Market conditions
* Historical project data

AI can then help identify:

* Projects with increasing risk
* Projects with decreasing expected benefits
* Better combinations of projects
* Resource conflicts
* Opportunities for portfolio improvement

### Example

If an AI system detects that a high-risk project is consuming more resources than expected and its expected business benefit has decreased, management may:

* Reduce investment
* Delay the project
* Change its scope
* Stop the project
* Move resources to another project

---

# 47. Dynamic Portfolio Management

Traditional portfolio management may review projects periodically.

Modern portfolio management can continuously monitor:

* Project risk
* Cost
* Schedule
* Performance
* Benefits
* Resource utilization

If project conditions change, the portfolio can be adjusted.

This is called **dynamic portfolio management**.

---

# 48. Risk Management Process – Complete Flow

The complete risk management process can be represented as:

```text id="4w9l6q"
Identify Risks
      ↓
Categorize Risks
      ↓
Assess Probability and Impact
      ↓
Prioritize Risks
      ↓
Plan Risk Responses
      ↓
Implement Responses
      ↓
Monitor Risks
      ↓
Evaluate Schedule Impact
      ↓
Update Plans
      ↓
Review Portfolio
      ↓
Optimise and Diversify
```

---

# Quick Revision

## Risk

> An uncertain event or condition that can negatively affect a project.

## Risk Exposure

> **Risk Exposure = Probability × Impact**

## Main Risk Categories

* Project risk
* Technical risk
* Business risk
* People risk
* Requirement risk
* Schedule risk
* Cost risk
* External risk
* Security risk

## Risk Response Strategies

1. **Avoid** – Remove the risk.
2. **Mitigate** – Reduce probability or impact.
3. **Transfer** – Move responsibility to another party.
4. **Accept** – Accept the risk and prepare if necessary.

## Risk Management

> **Identification → Assessment → Planning → Response → Monitoring**

## Risk Register

A document used to record, assess, assign, and monitor project risks.

## Schedule Risk

The possibility that a risk will delay project activities or the overall project.

## PERT

> **Program Evaluation and Review Technique**

Uses:

* Optimistic time (O)
* Most likely time (M)
* Pessimistic time (P)

### PERT Expected Time

> **TE = (O + 4M + P) / 6**

### PERT Standard Deviation

> **SD = (P − O) / 6**

### PERT Variance

> **Variance = [(P − O) / 6]²**

## RAPP

> **Risk Adjusted Portfolio Performance**

Evaluates portfolio performance while considering both **return and risk**.

## Portfolio Optimisation

Selecting the best combination of projects considering:

* Benefits
* Risk
* Cost
* Resources
* Strategic value

## Portfolio Diversification

Spreading resources across different projects with different risk characteristics to reduce dependence on a single project.

## Diversification 2.0

A modern approach using:

* AI
* Predictive analytics
* Real-time data
* Risk analytics
* Dynamic resource allocation
* Continuous portfolio monitoring

### One-Line Memory Trick

> **Risk → Categories → Identify → Assess → Plan → Manage → Schedule Risk → PERT → RAPP → Optimise → Diversify**
