urs truly. 

---

### **Question 1**
**Question:**  
A programmer develops a system to calculate the total sales of a retail shop using two different approaches:
* **Approach A:** Provides step-by-step instructions to calculate the total sales.
* **Approach B:** Specifies the desired result without defining the sequence of operations.

Identify the programming paradigm used in each approach and explain TWO differences between them.

**Answer:**
* **Approach A:** **Imperative Programming**
* **Approach B:** **Declarative Programming**
* **Two Differences:**
  1. **Focus:** Imperative programming focuses on **how** to solve a problem using explicit step-by-step instructions, whereas declarative programming focuses on **what** result needs to be achieved.
  2. **Control Flow / Sequence of Operations:** Imperative programming requires the developer to explicitly define the exact sequence of operations, whereas declarative programming abstracts away the control flow and lets the underlying system determine how to produce the result.

---

### **Question 2**
**Question:**  
A university intends to develop an online consultation booking system that allows students to schedule appointments with lecturers. The following requirements have been identified:
* Students should be able to book consultation appointments easily.
* The system shall prevent students from booking unavailable time slots.
* The system shall display available appointments within three seconds.

Explain the different levels of software requirements and classify the statements accordingly.

**Answer:**
* **Levels of Software Requirements:**
  1. **User Requirements:** High-level statements describing the services and expectations from the perspective of the end-users.
  2. **System Requirements:** Detailed specifications of the system’s functions, behaviors, and operational constraints written for developers.
* **Classification:**
  * *"Students should be able to book consultation appointments easily."* $\rightarrow$ **User Requirement**
  * *"The system shall prevent students from booking unavailable time slots."* $\rightarrow$ **System Requirement** *(Functional)*
  * *"The system shall display available appointments within three seconds."* $\rightarrow$ **System Requirement** *(Non-functional / Performance)*

---

### **Question 3**
**Question:**  
ABC Company plans to replace its manual inventory management system with a web-based application. However, the company has a limited budget, outdated computers, inexperienced employees, and a six-month implementation deadline.  
Discuss FIVE aspects that the company should evaluate before deciding whether to proceed with the proposed system.

**Answer:**  
The company should conduct a feasibility study evaluating the **TELOS** aspects:
1. **Technical Feasibility:** Evaluate whether the company has sufficient technology, hardware (e.g., upgrading outdated computers), software, and technical expertise to build and support the system.
2. **Economic Feasibility:** Evaluate the financial viability and cost-effectiveness of the project given the company's limited budget.
3. **Legal Feasibility:** Evaluate whether the proposed system complies with all relevant laws, regulations, software licensing, and data privacy policies.
4. **Operational Feasibility:** Evaluate how well the system will fit into daily operations and whether inexperienced employees can adopt and operate it effectively (e.g., training requirements).
5. **Schedule Feasibility:** Evaluate whether the proposed system can realistically be developed and deployed within the six-month deadline.

---

### **Question 4**
**Question:**  
A developer is designing an online food ordering system. The system consists of three main components responsible for:
* Managing food items, customer orders and business rules.
* Displaying menus and order information to customers.
* Receiving customer actions and coordinating system operations.

Identify a suitable architectural pattern for this system. Explain the responsibilities of its components and illustrate their interaction using a diagram.

**Answer:**
* **Architectural Pattern:** **Model-View-Controller (MVC)** architecture.
* **Component Responsibilities:**
  * **Model:** Manages data (food items, customer orders) and business logic/rules.
  * **View:** Displays menus, order information, and user interface elements to the customers.
  * **Controller:** Receives customer inputs/actions and coordinates application operations between the Model and the View.
* **Interaction Diagram:**
  ```text
  [ Customer / User ]
       │         ▲
  (1) Input   (4) Displays Menu / Order Info
       ▼         │
  [ Controller ] │
       │         │
  (2) Updates / Coordinates
       ▼         │
    [ Model ] ───┘ (3) Sends Updated Data to [ View ]
  ```
  *(Note: In standard MVC, the User sends actions to the **Controller**, the Controller updates/queries the **Model**, the Model updates the **View**, and the **View** renders the display back to the User.)*

---

### **Question 5**
**Question:**  
A hospital stores patient information separately across its registration, pharmacy and billing departments. This has resulted in duplicated records, inconsistent information and difficulties in sharing data.  
Explain THREE ways a well-designed data architecture could help the hospital overcome these problems.

**Answer:**
1. **Reduces Data Duplication:** Consolidates patient records so the same patient details do not have to be stored repeatedly across registration, pharmacy, and billing departments.
2. **Improves Data Quality and Consistency:** Ensures that when a patient's information (e.g., phone number or address) is updated in one place, it remains accurate and consistent across all departments.
3. **Improves Data Sharing and Accessibility:** Establishes a centralized database structure, allowing authorized staff across different departments to easily access and share patient information seamlessly.

---

### **Question 6**
**Question:**  
A college plans to develop a student registration database. The development team performs the following activities:
* Identifies students, courses and lecturers as important entities.
* Defines tables, attributes, primary keys and foreign keys.
* Creates the actual database using MySQL.

Identify the database design stage associated with each activity and explain its purpose.

**Answer:**
1. **Identifies students, courses and lecturers as important entities** $\rightarrow$ **Conceptual Data Modeling**
   * *Purpose:* Provides a high-level view of key business entities and their relationships without focusing on technical implementation details.
2. **Defines tables, attributes, primary keys and foreign keys** $\rightarrow$ **Logical Data Modeling**
   * *Purpose:* Defines the detailed data structure, attributes, relationships, and keys (primary/foreign) independently of any specific database platform.
3. **Creates the actual database using MySQL** $\rightarrow$ **Physical Data Modeling**
   * *Purpose:* Implements and stores the physical database design inside a specific Database Management System (DBMS) such as MySQL.

---

### **Question 7**
**Question:**  
Consider the following two approaches used to retrieve students who scored above 80 marks.
* **Approach A:**
  ```python
  result = []
  for student in students:
      if student["marks"] > 80:
          result.append(student)
  ```
* **Approach B:**
  ```sql
  SELECT *
  FROM Students
  WHERE Marks > 80;
  ```

Identify the programming paradigm demonstrated by each approach and explain how their problem-solving methods differ.

**Answer:**
* **Approach A:** **Imperative Programming**
  * *Problem-solving method:* Explicitly defines the step-by-step instructions to solve the problem—creating an empty list, iterating through every student record using a `for` loop, checking if marks are greater than 80, and appending matching records to the result list.
* **Approach B:** **Declarative Programming**
  * *Problem-solving method:* Directly specifies the desired result (retrieving all records from `Students` where `Marks > 80`) without defining the underlying step-by-step execution procedure.

---

### **Question 8**
**Question:**  
A software developer wants to create a mathematical calculation module that produces consistent results, avoids modifying existing data and minimises unintended changes to the system.  
Recommend a suitable programming paradigm and explain THREE concepts associated with the recommended paradigm.

**Answer:**
* **Recommended Paradigm:** **Functional Programming**
* **Three Associated Concepts:**
  1. **Pure Functions:** Functions that always produce the exact same output for the same given inputs and cause no side effects (they do not alter external variables or state).
  2. **Immutability:** Data cannot be modified after it is created; operations return new data rather than mutating existing data, which prevents unintended system changes.
  3. **First-Class Functions:** Functions are treated like regular values/variables—they can be assigned to variables, passed as arguments into other functions, and returned from functions.

---

### **Question 9**
**Question:**  
An online shopping system provides a registration function with the following requirements:
* Username must not be empty.
* Password must contain at least eight characters.
* Email address must be valid.
* Password and confirmation password must match.

Design FIVE test cases to verify the registration function. Your answer should include `Test Case ID`, `Test Description`, `Test Input`, and `Expected Result`.

**Answer:** *(Incorporating the lecturer's examples and covering all 4 requirements + 1 valid case)*

| Test Case ID | Test Description | Test Input | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC01** | Verify registration with valid inputs | Username: `Ali`<br>Email: `ali@yahoo.com`<br>Password: `password123`<br>Confirm Password: `password123` | Registration successful. |
| **TC02** | Verify registration with an empty username | Username: *(blank)*<br>Email: `ali@yahoo.com`<br>Password: `password123`<br>Confirm Password: `password123` | Registration rejected / denied; error message displayed stating username cannot be empty. |
| **TC03** | Verify registration with a password shorter than 8 characters | Username: `Ali`<br>Email: `ali@yahoo.com`<br>Password: `123456`<br>Confirm Password: `123456` | Registration rejected; error message displayed stating password must contain at least 8 characters. |
| **TC04** | Verify registration with an invalid email address | Username: `Ali`<br>Email: `aliyahoo.com`<br>Password: `password123`<br>Confirm Password: `password123` | Registration rejected; error message displayed stating email address is invalid. |
| **TC05** | Verify registration with mismatched password and confirmation password | Username: `Ali`<br>Email: `ali@yahoo.com`<br>Password: `12345678`<br>Confirm Password: `123456789` | Registration rejected; password mismatch message displayed. |

---

### **Question 10**
**Question:**  
A university examination system accepts marks ranging from 0 to 100.  
Propose suitable test inputs to verify that the system correctly handles valid and invalid examination marks. Justify your selection.

**Answer:**
* **Proposed Test Inputs:** **`-1`, `0`, `1`, `99`, `100`, `101`**
  * **`-1`** $\rightarrow$ Invalid (rejected; just below the minimum boundary)
  * **`0`** $\rightarrow$ Valid (accepted; minimum valid boundary)
  * **`1`** $\rightarrow$ Valid (accepted; just above the minimum boundary)
  * **`99`** $\rightarrow$ Valid (accepted; just below the maximum boundary)
  * **`100`** $\rightarrow$ Valid (accepted; maximum valid boundary)
  * **`101`** $\rightarrow$ Invalid (rejected; just above the maximum boundary)
* **Justification:** Selected using **Boundary Value Analysis (BVA)** because software defects most frequently occur at the extreme edges (boundaries) of an input range rather than in the middle.

---

### **Question 11**
**Question:**  
A company has been operating an online shopping system for three years. The following issues and requests have been reported:
* **a.** The system incorrectly calculates discounts during checkout.
* **b.** The system needs to support a newly introduced operating system.
* **c.** Customers request a new product recommendation feature.

Recommend the most suitable software maintenance activity for each situation and justify your answers.

**Answer:**
* **a. Corrective Maintenance:** Fixing bugs, errors, or defects discovered after the software has been deployed (e.g., fixing the discount calculation error).
* **b. Adaptive Maintenance:** Modifying the software to keep it functioning properly in a new or changing technical environment (e.g., supporting a newly introduced operating system).
* **c. Perfective Maintenance:** Enhancing the system by adding new features or improving performance/functionality based on evolving user or customer needs (e.g., adding a product recommendation feature).

---

### **Question 12**
**Question:**  
A software company has taken over an existing payroll system from another development team. The system was developed 15 years ago using an outdated programming language. Its documentation is incomplete, its modules are highly dependent on one another, and the original developers have resigned.  
Discuss FIVE factors that could increase the effort and cost of maintaining this system.

**Answer:** *(Direct from the answer slide & lecture)*
1. **Program Age:** The payroll system is 15 years old. Older systems are generally more difficult to maintain because they may contain outdated technologies and poorly structured code.
2. **Programming Language:** The system uses an outdated programming language. Developers with the required programming skills may be difficult to find, increasing training and maintenance costs.
3. **Documentation Quality:** Incomplete documentation makes it difficult for new developers to understand the system's architecture, business logic, and implementation. More time is required to investigate the existing code.
4. **Module Independence:** The system contains highly dependent modules *(high/tight coupling)*. Modifying one module may affect other modules, increasing the complexity of maintenance and the amount of regression testing required.
5. **Staff Stability:** The original developers have resigned, resulting in a loss of system knowledge. New developers must spend additional time understanding the existing system before performing maintenance.
