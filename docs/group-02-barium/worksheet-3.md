# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|Teacher|Represents the class adviser or supervising instructor for the classroom section.|Needed so the adviser can monitor overall cleaning completion, review records and ratings, and add remarks or approvals.|
|Student|Represents a general student in the class, serving as the parent/base class for Cleaner and Leader. |Avoids duplicating common attributes (name, section, status) and behavior (updateStatus()) across different student roles|
|Cleaner|Represents a regular student assigned to perform daily cleaning tasks and evaluate their own work|Needed to model standard students who complete chores, update their status, and submit self-ratings (rateSelf()).|
|Leader|Represents a student leader or class officer who assigns tasks, inspects work, and gives scores and feedback|Needed because leaders have extra responsibilities beyond a regular cleaner, such as assigning tasks, rating quality and time (rateQuality(), rateTime()), and writing feedback (giveFeedback()).| 
|CleaningTask|Represents a specific classroom cleaning chore, including its assigned area, schedule date, and completion status|Needed to track individual assignments, link tasks to students, and record whether each task is finished or pending.|

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Cleaner — Inheritance — Student | Cleaner is a specialized kind of Student. It inherits name, section, status, and updateStatus() while adding assignedTask and rateSelf(). |
| Leader — Inheritance — Studen | Leader is also a specialized kind of Student. It inherits common student data and updateStatus() while adding leadership and evaluation methods (rateQuality(), rateTime(), giveFeedback()). |
| Teacher — Aggregation — Student | A Teacher oversees the Student objects in a section, using a hollow diamond because students exist independently of the teacher. |
| Leader — Association — Cleaner | A Leader directly supervises, evaluates, and gives feedback to Cleaner members during cleaning duty. |
| Leader — Association — CleaningTask | A Leader creates, assigns, and checks the completion status of CleaningTask items. |
| Cleaner — Association — CleaningTask | A Cleaner is assigned to perform CleaningTask items and updates their completion status in the system. |










#### C. Overall Design Explanation

In the Cleaning Assignment System, Student acts as the core base class holding shared student information and status tracking, while Cleaner and Leader extend it to represent specific roles in the classroom cleaning process. A Leader assigns and manages CleaningTask items, inspects work, and evaluates Cleaner members through quality scores, time scores, and feedback, while Cleaner objects view and perform their assigned tasks, update their status, and provide self-ratings. Finally, Teacher aggregates the Student group to oversee overall cleanliness progress and records across the classroom.PSHS-DRC Area/Location: Classroom
