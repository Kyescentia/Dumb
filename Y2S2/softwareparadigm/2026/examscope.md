by urs truly.

---

## **Chapter 1: Software Paradigm**
* **Slide Deck:** *Software Paradigm (TARUMT)*
* **Topics Covered in Slides:**
  * Why we build software & Software Development Lifecycle (SDLC)
  * Definition & Categories of Software Paradigms (Algorithmic, Analysis-Synthesis-Evaluation, Formal Design, AI, Theory of Evolutionary Design)
  * Classification of Paradigms (Imperative, Object-Oriented, Declarative, Functional, Event-Driven, Concurrent, Component-Based, Aspect-Oriented, Reactive, AI, Search-Based)
  * **Declarative vs. Imperative Paradigm** *(Slide 32)*
  * Software Engineering Principles: Functional-Oriented Principles *(Slide 35)*, Object-Oriented Principles *(Slide 36)*, SOLID *(Slides 37–38)*, YAGNI *(Slide 39)*, Modularity & Abstraction *(Slide 40)*
* **Paired Revision Question(s):**
  * **Question 1:** *Imperative vs. Declarative Programming* (identifying Approach A as Imperative and Approach B as Declarative, and explaining two differences). *(Also heavily covered in Chapter 5a).*
  * *(Related to Question 8: Functional-Oriented Principles on Slide 35 — Immutability, First-Class Functions, Pure Functions).*

---

## **Chapter 2: Requirements**

### **Chapter 2a: System Requirements**
* **Slide Deck:** *Chapter 2a – System Requirements*
* **Topics Covered in Slides:**
  * **User Requirements vs. System Requirements** *(Slides 3–13)* — definitions, target readers, and writing system requirements from user requirements *(Slides 12–13)*
  * **Functional vs. Non-Functional Requirements** *(Slides 14–28)* — Product, Organizational, and External NFRs
  * Problems with Natural Language Specification *(Slides 29–36)* — Lack of clarity, Requirements confusion, Requirements amalgamation
* **Paired Revision Question(s):**
  * **Question 2:** *Levels of Software Requirements* (explaining User vs. System requirements and classifying the university consultation booking statements).
  * **Lecturer's Exam Tip:** Be prepared to *write* proper system requirements based on a scenario (refer to the Past Year Question exercise on *Slides 12–13*).

### **Chapter 2b: Requirement Engineering**
* **Slide Deck:** *Chapter 2b – Requirement Engineering*
* **Topics Covered in Slides:**
  * What is Requirement Engineering & RE Process *(Slides 2–3)*
  * **1. Feasibility Study — TELOS** *(Slides 4–10)*: Technical, Economic, Legal, Operational, Schedule feasibility
  * **2. Requirement Elicitation & Analysis** *(Slides 11–23)*: Stakeholders, Elicitation Techniques (Interviews, Forms/Questionnaires, Observations, Scenarios, Prototyping)
  * **3. Requirement Classification & Organization** *(Slides 24–25)*
  * **4. Requirement Prioritization & Negotiation** *(Slides 26–28)*
  * **5. Requirement Specification & Validation** *(Slides 29–32)*: Validity, Consistency, Completeness checks
* **Paired Revision Question(s):**
  * **Question 3:** *Feasibility Study (TELOS)* — evaluating the five aspects (Technical, Economic, Legal, Operational, Schedule) for ABC Company's proposed web-based inventory system *(Slides 5–10)*.

---

## **Chapter 3: Software Design & Architecture**

### **Chapter 3 (a): Introduction to Design & Software Architecture**
* **Slide Deck:** *Introduction to Design / Software Architecture*
* **Topics Covered in Slides:**
  * Software Design Process (Architectural, Abstract, Interface, Component, Data Structure, Algorithm Design) *(Slides 2–5)*
  * Levels of Design (Architectural, High-Level, Detailed) *(Slides 6–9)*
  * Disciplines of Architecture (System Architecture vs. Enterprise Architecture) *(Slides 10–12)*
  * Importance of Software Architecture *(Slides 13–22)*
  * Software Architecture Contexts (Technical, Project Lifecycle, Business, Professional) *(Slides 23–26)*
  * Architecture Goals & Constraints *(Slides 27–29)*
* **Paired Revision Question(s):** *(Foundational background for Question 4; no standalone revision question).*

### **Chapter 3 (b): Software Architecture Styles**
* **Slide Deck:** *Chapter 3 (b) – Software Architecture Styles*
* **Topics Covered in Slides:**
  * Architectural Styles vs. Architectural Patterns *(Slides 3–8)*
  * Classification of Architectural Patterns *(Slide 9)*
  * Hierarchical Systems & Layered Architecture (Open vs. Closed, 3-Layered, 4-Layered, Advantages/Disadvantages, Partitioning) *(Slides 10–23)*
  * Distributed Systems: Client-Server (2-Tier), Thin vs. Fat Clients, N-Tier Architecture *(Slides 24–36)*
* **Paired Revision Question(s):** *(No standalone revision question; lecturer noted Question 4 is specifically NOT Layered Architecture).*

### **Chapter 3 (c): Software Architecture Patterns**
* **Slide Deck:** *Chapter 3 (c) – Software Architecture Patterns*
* **Topics Covered in Slides:**
  * Repository Design Pattern *(Slides 3–4)*
  * **Model-View-Controller (MVC)** *(Slides 5–11)* — Model, View, Controller roles, Quality properties, Interaction diagram *(Slide 6)* & Web application example *(Slide 11)*
  * Model-View-ViewModel (MVVM) *(Slides 12–14)*
  * Model-View-Presenter (MVP) *(Slides 15–17)* — Problems of MVC, MVP components & diagram
  * Comparison of MVC, MVP, and MVVM *(Slide 18)*
* **Paired Revision Question(s):**
  * **Question 4:** *Model-View-Controller (MVC)* — identifying MVC for the online food ordering system, explaining Model/View/Controller responsibilities *(Slides 5, 7–9)*, and drawing the interaction diagram *(Slide 6 or Slide 11)*.
  * **Lecturer's Exam Tip:** Make sure you also understand the differences between **MVC and MVP** *(Slides 15–18)*.

---

## **Chapter 4: Data Architecture**
* **Slide Deck:** *AMCS2033 Software Paradigm – Data Architecture*
* **Topics Covered in Slides:**
  * What is Data Architecture & Legacy File-Based Systems ("The Chaos") *(Slides 2–3)*
  * **Importance of Data Architecture** *(Slides 4–5)* — manages growing data, standardizes/connects data across departments, supports advanced apps, improves data quality (reduces duplication/silos), creates business value
  * Terminology (Platform, Data model, Framework, Component, Pattern) *(Slides 6–7)*
  * Types of Data Architecture: **Centralised vs. Decentralised** *(Slides 8–9)*
  * Data Modeling Purpose *(Slide 10)*
  * **Database Design Stages** *(Slides 11–18)*:
    * **Stage 1: Conceptual Modeling** — Entities, Attributes, Relationships, Multiplicity *(Slides 11–13)*
    * **Stage 2: Logical Modeling** — Relational Schema (Tables, Rows/Tuples, Keys), Entity/Referential Integrity, Anomalies/Normalization *(Slides 14–16)*
    * **Stage 3: Physical Implementation** — Translating to target DBMS using DDL (e.g., MySQL) *(Slide 17)*
    * Comparison of the Three Data Models *(Slide 18)*
* **Paired Revision Question(s):**
  * **Question 5:** *Importance of Well-Designed Data Architecture* — explaining 3 ways it solves hospital record duplication, inconsistency, and data sharing issues *(Slides 4, 8)*.
  * **Question 6:** *Database Design Stages* — identifying Conceptual, Logical, and Physical Data Modeling for the college student registration database and explaining each stage's purpose *(Slides 11–18)*.

---

## **Chapter 5: Programming Paradigms**

### **Chapter 5 (a): Introduction to Programming Paradigm – Part 1**
* **Slide Deck:** *Chapter 5 (a) – Introduction to Programming Paradigm – Part 1*
* **Topics Covered in Slides:**
  * Definition & Overview of Programming Paradigms *(Slides 2–4)*
  * **Imperative Programming** *(Slides 5–7)* — step-by-step commands, mutable state, control structures (conditionals/loops), advantages & disadvantages
  * Procedural Programming *(Slide 8)*
  * Object-Oriented Programming (OOP) *(Slides 9–13)* — principles, concepts, benefits
  * Event-Driven Programming *(Slides 14–16)* — Event, Event Handler, Event Listener
  * **Declarative Programming** *(Slides 17–18)* — concentrating on the objective, abstraction of control flow, higher-level structures; examples: **SQL**, HTML
* **Paired Revision Question(s):**
  * **Question 1:** *Imperative vs. Declarative Paradigms* *(Slides 5–6, 17)*.
  * **Question 7:** *Code Comparison (Python `for` loop vs. SQL `SELECT` query)* — identifying Imperative vs. Declarative programming and explaining how their problem-solving methods differ *(Slides 5–6, 17–18)*.

### **Chapter 5 (b): Introduction to Programming Paradigm – Part 2**
* **Slide Deck:** *Chapter 5 (b) – Introduction to Programming Paradigm – Part 2*
* **Topics Covered in Slides:**
  * Declarative Programming Recap *(Slides 2–3)*
  * **Functional Programming** *(Slides 4–17)*:
    * Core concept (mathematical functions, declarative style) *(Slide 4)*
    * **Key Terms & Concepts** *(Slides 5–16)*: **Pure functions** *(Slide 6)*, Recursion (Head, Tail, Tree, Indirect, Nested) *(Slides 7–14)*, Referential transparency *(Slide 15)*, **First-Class & Higher-Order functions** *(Slide 15)*, **Immutable variables** *(Slide 16)*
    * Advantages & Disadvantages *(Slide 17)*
  * Generative Programming *(Slides 18–19)*
  * Aspect-Oriented Programming (AOP) *(Slides 20–24)* — Aspect, Join Point, Advice, Pointcut, Aspect Weaver
  * Automata-Based Programming *(Slides 25–27)* — FSM, Pushdown automata, Cellular automata, Turing machine
* **Paired Revision Question(s):**
  * **Question 8:** *Functional Programming* — recommending Functional Programming for a consistent, side-effect-free mathematical calculation module and explaining three concepts: **Pure Functions, Immutability, and First-Class Functions** *(Slides 4–6, 15–16)*.

---

## **Chapter 6: Software Testing**
* **Slide Deck:** *Chapter 6 – Software Testing*
* **Topics Covered in Slides:**
  * Software Testing Fundamentals & Main Goals (Validation Testing vs. Defect Testing) *(Slides 3–6)*
  * Levels of Testing *(Slides 7–20)*: Unit Testing, Integration Testing (Top-Down, Bottom-Up, Regression), System Testing, Acceptance Testing (UAT, Beta Testing)
  * Testing Techniques: Black Box Testing *(Slide 21)*, Test Data (Live vs. Artificial Data) *(Slides 22–26)*, Performance/Stress Testing *(Slides 27–29)*, Back-to-Back Testing *(Slides 30–32)*
  * Testing Strategies: Proactive vs. Reactive Approaches *(Slides 33–38)*
  * **Test Case Design & Planning** *(Slides 39–49)*:
    * Test Plan Contents & **Test Case Recording Table** *(Slides 40–48, esp. Slide 46)*
    * **Three Approaches for Test Case Design** *(Slide 49)*: **Requirements-based testing**, **Partition testing**, Structural testing
  * Testing Principles / Guidelines *(Slides 50–53)*
* **Paired Revision Question(s):**
  * **Question 9:** *Designing Test Cases* — creating 5 test cases (`TC01`–`TC05`) for the online shopping registration requirements using Requirements-Based Testing *(Slides 46, 49)*.
  * **Question 10:** *Valid & Invalid Input Testing (Boundary Values / Partition Testing)* — proposing test inputs (`-1, 0, 1, 99, 100, 101`) for exam marks ranging from 0 to 100 and justifying the selection *(Slide 49)*.

---

## **Chapter 7: Software Maintenance & Support**
* **Slide Deck:** *Software Maintenance & Support*
* **Topics Covered in Slides:**
  * Customer Support & User Problem Arrival Rate *(Slides 2–4)*
  * Customer Support Layers (Outer Layer vs. Inner Layer, FAQ Database) *(Slide 5)*
  * Software Maintenance Overview *(Slides 6–8)*
  * **Three Types of Software Maintenance** *(Slides 9–11)*:
    * **Corrective Maintenance** *(Slide 9)*
    * **Adaptive Maintenance** *(Slide 10)*
    * **Perfective Maintenance** *(Slide 11)*
  * **Factors Affecting Maintenance Effort / Cost** *(Slides 12–16)*:
    * Module Independence, Programming Language *(Slide 12)*
    * Programming Style, Validation & Testing *(Slide 13)*
    * Documentation Quality, Configuration Management *(Slide 14)*
    * Application Domain, Staff Stability *(Slide 15)*
    * Program Age, Hardware Stability *(Slide 16)*
  * Maintenance Costs, Change Requests & Change Control Process *(Slides 17–22)*
* **Paired Revision Question(s):**
  * **Question 11:** *Types of Software Maintenance* — matching discount bug $\rightarrow$ **Corrective**, new OS support $\rightarrow$ **Adaptive**, and new recommendation feature $\rightarrow$ **Perfective** *(Slides 9–11)*.
  * **Question 12:** *Factors Increasing Maintenance Effort & Cost* — identifying and explaining 5 factors from the legacy payroll scenario: **Program Age, Programming Language, Documentation Quality, Module Independence, and Staff Stability** *(Slides 12, 14–16)*.

---

### **Quick Exam-Scope Summary Table**

| Chapter | Slide Deck | Revision Question(s) | Core Exam Topic |
| :--- | :--- | :--- | :--- |
| **Ch. 1** | Software Paradigm | Q1 | Imperative vs. Declarative Paradigm |
| **Ch. 2a** | System Requirements | Q2 | User vs. System Requirements (plus writing system requirements) |
| **Ch. 2b** | Requirement Engineering | Q3 | Feasibility Study (TELOS) |
| **Ch. 3c** | Software Architecture Patterns | Q4 | MVC Pattern, Component Roles & Diagram (also review MVP) |
| **Ch. 4** | Data Architecture | Q5, Q6 | Benefits of Data Architecture; Conceptual / Logical / Physical DB Design |
| **Ch. 5a** | Programming Paradigm (Part 1) | Q1, Q7 | Imperative (loops) vs. Declarative (SQL) |
| **Ch. 5b** | Programming Paradigm (Part 2) | Q8 | Functional Programming (Pure Functions, Immutability, First-Class Functions) |
| **Ch. 6** | Software Testing | Q9, Q10 | Test Case Design Table; Boundary Value / Partition Testing |
| **Ch. 7** | Software Maintenance & Support | Q11, Q12 | Corrective / Adaptive / Perfective Maintenance; Factors Affecting Maintenance Cost |
