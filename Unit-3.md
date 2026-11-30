# Software Project Management

# Effort Estimation

---

# 1. Meaning of Effort Estimation

**Effort estimation** is the process of predicting the amount of work required to comllete a software project.

Effort is usually measured in:

* Person-hours
* Person-days
* Person-months

### Simple Definition

> Effort estimation is the process of estimating how much human work is required to develop a software system.

### Example

Suppose a project requires:

* 2 developers
* 3 months of work

Then the approximate effort is:

> **Effort = 2 × 3 = 6 person-months**

Effort estimation is different from duration.

For example:

* Effort = 12 person-months
* Duration = 6 months
* Required average team size = 2 people

---

# 2. Importance of Effort Estimation

Effort estimation is important because it helps the project manager to:

* Prepare the project budget
* Determine team size
* Allocate resources
* Prepare the schedule
* Estimate project cost
* Set realistic deadlines
* Evaluate project feasibility
* Manage risks
* Monitor project progress

Poor estimation can lead to:

* Cost overruns
* Schedule delays
* Staff shortages
* Poor quality
* Customer dissatisfaction
* Project failure

---

# 3. Problems with Estimation Basis

The **estimation basis** is the information or assumptions used to estimate software effort, cost, and time.

Software estimation is difficult because the information available during the early stages of a project is often incomplete or uncertain.

## 3.1 Unclear Requirements

At the beginning of a project, all requirements may not be known.

If requirements are unclear, it is difficult to determine the size and effort of the software.

---

## 3.2 Changing Requirements

Customer requirements may change during development.

Changes can increase:

* Software size
* Development effort
* Cost
* Schedule

Therefore, an estimate made at the beginning may become inaccurate later.

---

## 3.3 Lack of Historical Data

Estimation becomes difficult when an organization does not have information about previous similar projects.

Historical data can help estimate:

* Effort
* Cost
* Productivity
* Development time

---

## 3.4 New Technology

If the project uses new technology, there may be little previous experience available.

For example:

> A team developing its first AI-based application may find it difficult to estimate the required effort.

---

## 3.5 Different Developer Skills

Two teams may take different amounts of time to complete the same project because their experience and skills are different.

---

## 3.6 Software Complexity

Complex systems are difficult to estimate.

Factors such as:

* Multiple integrations
* Security requirements
* Real-time processing
* Large databases
* Distributed systems

can increase effort.

---

## 3.7 Uncertain Productivity

Developer productivity is not constant.

One developer may complete a task faster than another because of:

* Experience
* Technical skills
* Tools
* Domain knowledge

---

## 3.8 External Factors

Estimation may be affected by:

* Vendor delays
* Hardware problems
* Regulatory changes
* Market changes
* Third-party service problems

---

## 3.9 Over-Optimistic Estimates

Sometimes managers or developers provide estimates that are too low because they want to satisfy the customer or meet a deadline.

This can result in unrealistic schedules.

---

## 3.10 Estimation Uncertainty

The accuracy of an estimate is generally lower when the project is at an early stage.

As more information becomes available, estimates can be updated and improved.

---

# 4. Estimation Techniques

Software effort can be estimated using different techniques.

The major techniques include:

1. Expert Judgment
2. Analogy-Based Estimation
3. Top-Down Estimation
4. Bottom-Up Estimation
5. Algorithmic Estimation
6. Function Point Analysis
7. COCOMO
8. AI-Based Estimation

---

## 4.1 Expert Judgment

Experienced project managers, developers, or domain experts estimate the effort based on their experience.

### Advantages

* Simple
* Fast
* Useful when historical data is limited
* Uses practical experience

### Disadvantages

* Subjective
* Depends on expert experience
* Different experts may provide different estimates

---

# 5. Analogy-Based Estimation

In this technique, the current project is compared with similar projects completed in the past.

### Example

Suppose:

* Previous project effort = 20 person-months
* New project is approximately 25% larger

The estimated effort may be approximately:

> 20 + 25% of 20 = 25 person-months

### Advantages

* Easy to understand
* Uses real project experience
* Useful when similar historical projects exist

### Disadvantages

* Requires reliable historical data
* Similarity between projects may be difficult to determine

---

# 6. Top-Down Estimation

In **top-down estimation**, the total project effort is estimated first and then divided among different components.

### Example

Suppose the total estimated effort is:

> 100 person-months

It may then be divided into:

* Requirements = 10 person-months
* Design = 20 person-months
* Coding = 40 person-months
* Testing = 25 person-months
* Documentation = 5 person-months

### Advantage

Fast and useful during early planning.

### Disadvantage

Individual tasks may not be estimated accurately.

---

# 7. Bottom-Up Estimation

In **bottom-up estimation**, the project is divided into smaller tasks.

Each task is estimated separately, and the estimates are added together.

### Example

```text
Requirement Analysis = 10 days
Design               = 15 days
Coding               = 40 days
Testing              = 20 days
Documentation        = 5 days
--------------------------------
Total                = 90 days
```

### Advantages

* More detailed
* Can provide accurate estimates
* Helps with task-level planning

### Disadvantages

* Takes more time
* Requires detailed knowledge of project activities
* Some tasks may be missed

---

# 8. Albrecht Function Point Analysis

**Albrecht Function Point Analysis (FPA)** is a technique for estimating software size based on the functionality provided to the user.

It was introduced by **Allan J. Albrecht**.

Instead of counting lines of code, Function Point Analysis measures the amount of functionality delivered by the software.

### Simple Definition

> Function Point Analysis measures software size based on the functions and services provided to users.

This makes it possible to estimate software size before the actual code is written.

---

# 9. Components of Albrecht Function Point Analysis

Traditional Function Point Analysis considers five types of functions.

## 9.1 External Inputs (EI)

Inputs are data entering the system from outside.

Examples:

* Login details
* Customer registration
* Order details
* Employee information

---

## 9.2 External Outputs (EO)

Outputs are information produced by the system.

Examples:

* Reports
* Invoices
* Salary slips
* Notifications

---

## 9.3 External Inquiries (EQ)

An inquiry is a request for information where the system retrieves and displays data without significant processing.

Examples:

* Checking account balance
* Searching for a product
* Checking student details

---

## 9.4 Internal Logical Files (ILF)

These are logical groups of data maintained by the system.

Examples:

* Customer database
* Student records
* Product records
* Employee database

---

## 9.5 External Interface Files (EIF)

These are data files or information maintained by another system but used by the software being developed.

Examples:

* External payment system data
* Government database
* External customer information

---

# 10. Function Point Calculation

The traditional method assigns weights to the five function types based on their complexity.

| Function Type                 | Low | Average | High |
| ----------------------------- | --: | ------: | ---: |
| External Input (EI)           |   3 |       4 |    6 |
| External Output (EO)          |   4 |       5 |    7 |
| External Inquiry (EQ)         |   3 |       4 |    6 |
| Internal Logical File (ILF)   |   7 |      10 |   15 |
| External Interface File (EIF) |   5 |       7 |   10 |

The weighted values are added to calculate the **Unadjusted Function Points (UFP)**.

### Formula

> **UFP = Sum of all weighted function counts**

---

# 11. Value Adjustment Factor

Traditional Albrecht FPA also considers general system characteristics that can affect the complexity of the software.

Examples include:

* Data communications
* Distributed processing
* Performance requirements
* Heavily used configuration
* Transaction rate
* Online data entry
* End-user efficiency
* Complex processing
* Reusability
* Installation ease
* Operational ease
* Multiple sites
* Facilitate change

These factors are used to calculate the **Value Adjustment Factor (VAF)**.

### Traditional Formula

> **Adjusted Function Points = UFP × VAF**

The adjusted function point value can then be used as a basis for effort estimation.

---

# 12. Advantages of Function Point Analysis

* Does not depend directly on programming language.
* Can be used before coding starts.
* Measures user-visible functionality.
* Useful for comparing projects.
* Can support effort and cost estimation.

# 13. Limitations of Function Point Analysis

* Counting can involve judgment.
* Requires trained estimators.
* Different people may produce different counts.
* Less suitable for some highly technical systems.
* Complexity classification can be subjective.

---

# 14. Functions Mark II

**Mark II Function Point Analysis** is an improved function-oriented software sizing method developed as an alternative to the original Function Point method.

It is also called **Mark-II Function Point Analysis**.

It measures software size based on the functional requirements of the system.

### Main Idea

Mark II focuses mainly on **transactions and data entities** involved in the system.

A transaction represents an interaction in which data is entered, processed, or produced.

---

# 15. Main Components of Mark II

Mark II mainly considers:

### 1. Input

Data entering the system.

### 2. Output

Information produced by the system.

### 3. Entity Types

Logical data entities involved in the transaction.

For example:

In a college system:

* Student
* Course
* Teacher
* Examination

may be treated as data entities.

---

# 16. Basic Mark II Measurement

The Mark II approach uses counts of:

* Input data elements
* Output data elements
* Entity types

to calculate the functional size.

A simplified representation is:

> **Mark II Size = Function of Input + Output + Entity Counts**

The exact calculation uses defined weighting rules and counting procedures.

## Advantages

* Provides a structured way to measure software functionality.
* Useful for effort estimation.
* Can be applied independently of programming language.
* Focuses on functional requirements.

## Limitations

* Requires trained people.
* Counting can involve judgment.
* May not represent all technical aspects of software.
* Less commonly taught or used than traditional Function Point Analysis in many organizations.

---

# 17. COCOMO Model

**COCOMO** stands for:

> **Constructive Cost Model**

It was developed by **Barry W. Boehm**.

COCOMO is an algorithmic model used to estimate:

* Software effort
* Development time
* Project cost

The original COCOMO model uses software size, usually measured in **KLOC**.

### KLOC

**KLOC = Kilo Lines of Code**

1 KLOC = 1,000 lines of source code.

---

# 18. Basic COCOMO

The basic COCOMO model uses equations to estimate effort and development time.

### Effort Formula

> **Effort = a × (KLOC)^b**

where:

* Effort is measured in person-months.
* KLOC is thousands of lines of code.
* `a` and `b` are constants depending on the project type.

### Development Time Formula

> **Development Time = c × (Effort)^d**

where:

* Development Time is measured in months.
* `c` and `d` are model constants.

---

# 19. COCOMO Project Modes

Original COCOMO classifies projects into three modes.

## 19.1 Organic Mode

Organic projects are relatively small and simple.

Characteristics:

* Small or medium-sized team
* Experienced developers
* Stable environment
* Familiar technology
* Relatively simple requirements

### Examples

* Small business application
* Simple data processing system

---

## 19.2 Semi-Detached Mode

Semi-detached projects have medium complexity.

Characteristics:

* Medium-sized projects
* Mixed team experience
* Moderate complexity
* Some unfamiliar technology

### Examples

* Medium-sized information systems
* Business applications with moderate complexity

---

## 19.3 Embedded Mode

Embedded projects are highly complex and have strict constraints.

Characteristics:

* High complexity
* Strong hardware/software interaction
* Strict performance requirements
* Strict regulations or constraints

### Examples

* Embedded control systems
* Real-time systems
* Safety-critical systems

---

# 20. COCOMO Model Types

COCOMO is commonly described in three levels:

## 20.1 Basic COCOMO

Uses only project size to estimate effort and development time.

## 20.2 Intermediate COCOMO

Uses project size along with **cost drivers** that affect development effort.

Examples:

* Product complexity
* Required reliability
* Team capability
* Development tools
* Hardware constraints

The formula can be represented as:

> **Effort = a × (KLOC)^b × EAF**

where:

**EAF = Effort Adjustment Factor**

---

## 20.3 Detailed COCOMO

Detailed COCOMO considers cost drivers and distributes effort across different development phases.

For example:

* Requirements
* Design
* Coding
* Testing
* Integration

This provides a more detailed estimation.

---

# 21. COCOMO Extensions

COCOMO has been extended and improved to handle modern software development environments.

The most important extension is:

> **COCOMO II**

COCOMO II was developed to address newer software development practices and technologies.

It supports projects involving:

* Object-oriented development
* Reuse
* Rapid development
* Modern programming languages
* Iterative development
* Component-based development

---

# 22. COCOMO II

COCOMO II provides several estimation models for different stages of development.

## 22.1 Application Composition Model

Used during early stages when the system is being developed using reusable components, prototypes, or application generators.

It often uses **Object Points**.

---

## 22.2 Early Design Model

Used when basic architecture and requirements are known but detailed information is not yet available.

It helps provide an early estimate.

---

## 22.3 Post-Architecture Model

Used when the software architecture is well understood.

It provides more detailed effort estimation using:

* Software size
* Scale factors
* Cost drivers
* Other project characteristics

---

# 23. Advantages of COCOMO

* Provides systematic estimation.
* Uses mathematical formulas.
* Helps estimate effort and schedule.
* Can be applied early in the project.
* Supports project planning.
* COCOMO II supports modern development environments.

# 24. Limitations of COCOMO

* Accurate size estimation can be difficult.
* KLOC may be difficult to predict before coding.
* Constants and parameters may not fit every organization.
* New technologies can reduce estimation accuracy.
* Human and organizational factors can be difficult to model.

---

# 25. AI-Based Estimation Tools

**AI-based estimation tools** use Artificial Intelligence and Machine Learning to estimate software effort, cost, duration, and resources.

These tools can learn from historical project data.

### Basic Process

```text
Historical Project Data
          ↓
Data Preparation
          ↓
AI / Machine Learning Model
          ↓
Pattern Learning
          ↓
New Project Information
          ↓
Effort / Cost Prediction
```

---

# 26. NLP-Based Requirement Analysis

**NLP** stands for:

> **Natural Language Processing**

NLP is a branch of Artificial Intelligence that enables computers to understand and process human language.

In software engineering, requirements are often written in natural language.

For example:

> "The system shall allow customers to register using their email address."

An NLP-based tool can analyze such requirements automatically.

---

# 27. NLP-Based Requirement Analysis

NLP can be used to extract useful information from software requirements.

It can help identify:

* Functional requirements
* Non-functional requirements
* Features
* Entities
* Actions
* Constraints
* Dependencies
* Ambiguous statements

### Example

Requirement:

> "The system shall allow students to register for courses online."

NLP can identify:

* Actor: Student
* Action: Register
* Object: Course
* Method: Online

This information can help estimate the size and complexity of the project.

---

# 28. Detecting Ambiguous Requirements Using NLP

Requirements may contain unclear words such as:

* Fast
* Easy
* User-friendly
* Secure
* Efficient
* Quickly

For example:

> "The system should respond quickly."

The word **quickly** is ambiguous because it does not specify a measurable response time.

An NLP-based tool can identify such unclear requirements and flag them for human review.

A better requirement would be:

> "The system shall respond to a user request within 2 seconds under normal load."

---

# 29. Automated Effort Estimation Using Historical Project Data

AI can use historical project data to automatically estimate the effort required for a new project.

## Historical Data May Include

* Project size
* Number of requirements
* Function points
* Number of modules
* Team size
* Developer experience
* Programming language
* Technology
* Complexity
* Development duration
* Actual effort
* Actual cost
* Number of defects

The AI model learns relationships between these factors and actual project effort.

---

# 30. AI-Based Effort Estimation Process

### Step 1: Collect Historical Data

Gather information from completed projects.

### Step 2: Clean the Data

Remove incorrect, missing, or inconsistent data.

### Step 3: Extract Features

Identify useful information such as:

* Number of requirements
* Function points
* Complexity
* Team size

### Step 4: Train the AI Model

The model learns patterns from historical projects.

### Step 5: Provide New Project Data

Information about the new project is provided to the model.

### Step 6: Generate Prediction

The AI predicts:

* Effort
* Cost
* Duration
* Resources

### Step 7: Human Review

The project manager reviews the prediction and adjusts it if necessary.

---

# 31. Example of AI-Based Estimation

Suppose an organization has historical data from 200 completed projects.

For each project, it has:

* Function points
* Number of developers
* Complexity
* Technology
* Actual effort

A machine learning model learns from this data.

For a new project, the input may be:

```text
Function Points = 500
Complexity = High
Developers = 6
Technology = Modern Web Framework
```

The AI model may predict:

```text
Estimated Effort = 45 person-months
Estimated Duration = 9 months
```

The project manager can then compare this prediction with expert judgment and other estimation techniques.

---

# 32. Benefits of AI-Based Estimation

AI-based estimation can:

* Process large amounts of historical data
* Identify patterns that humans may miss
* Produce estimates quickly
* Improve consistency
* Support cost estimation
* Predict resource requirements
* Update predictions as project information changes
* Reduce manual estimation work

---

# 33. Limitations of AI-Based Estimation

AI-based estimation also has limitations.

### 1. Depends on Data Quality

Poor historical data produces poor predictions.

### 2. Requires Sufficient Historical Data

A model needs enough relevant project examples to learn effectively.

### 3. New Technologies

If the new project uses technology not present in historical data, prediction may be less accurate.

### 4. Changing Requirements

Frequent requirement changes can make predictions inaccurate.

### 5. Lack of Explainability

Some complex AI models may not clearly explain why they produced a particular estimate.

### 6. Human Judgment is Still Required

AI predictions should be reviewed by experienced project managers.

---

# 34. Traditional Estimation vs AI-Based Estimation

| Traditional Estimation                            | AI-Based Estimation                                 |
| ------------------------------------------------- | --------------------------------------------------- |
| Uses expert judgment and mathematical models      | Uses AI/ML models and historical data               |
| Can be highly dependent on expert experience      | Learns patterns from previous projects              |
| May take more manual effort                       | Can produce predictions quickly                     |
| Difficult to process very large datasets manually | Can analyze large datasets                          |
| Useful when expert knowledge is available         | Useful when sufficient historical data is available |
| May be subjective                                 | Can provide more consistent predictions             |
| Still widely used                                 | Increasingly used as a supporting technique         |

---

# Quick Revision

## Effort Estimation

> Predicting the amount of human work required to complete a software project.

## Common Units

* Person-hours
* Person-days
* Person-months

## Problems with Estimation

* Unclear requirements
* Changing requirements
* Lack of historical data
* New technology
* Different developer skills
* Software complexity
* Uncertain productivity
* External factors
* Over-optimistic estimates

## Estimation Techniques

* Expert judgment
* Analogy
* Top-down
* Bottom-up
* Function Point Analysis
* COCOMO
* AI-based estimation

## Albrecht Function Point Analysis

Measures software size based on user-visible functionality.

Five main function types:

1. External Inputs
2. External Outputs
3. External Inquiries
4. Internal Logical Files
5. External Interface Files

## Mark II

A function-oriented sizing method that focuses on transactions and data entities.

## COCOMO

> **Constructive Cost Model**

Used to estimate software effort, cost, and development time.

Basic formula:

> **Effort = a × (KLOC)^b**

Three original project modes:

* Organic
* Semi-detached
* Embedded

Three common COCOMO levels:

* Basic
* Intermediate
* Detailed

## COCOMO II

An extension of COCOMO designed for modern software development.

Models include:

* Application Composition
* Early Design
* Post-Architecture

## NLP

> **Natural Language Processing**

AI technology used to process and understand human language.

In software engineering, NLP can analyze requirements and identify:

* Features
* Requirements
* Entities
* Actions
* Ambiguities
* Constraints

## AI-Based Effort Estimation

Uses historical project data and machine learning to predict:

* Effort
* Cost
* Duration
* Resources

### One-Line Memory Trick

> **Meaning → Problems → Techniques → Function Points → Mark II → COCOMO → COCOMO II → NLP → Historical Data → AI Prediction**
