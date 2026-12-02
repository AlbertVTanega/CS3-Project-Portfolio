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
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
|  |  |
|  |  |
|  |  |

#### C. Overall Design Explanation

In the Cleaning Assignment System, Student acts as the core base class holding shared student information and status tracking, while Cleaner and Leader extend it to represent specific roles in the classroom cleaning process. A Leader assigns and manages CleaningTask items, inspects work, and evaluates Cleaner members through quality scores, time scores, and feedback, while Cleaner objects view and perform their assigned tasks, update their status, and provide self-ratings. Finally, Teacher aggregates the Student group to oversee overall cleanliness progress and records across the classroom.PSHS-DRC Area/Location: Classroom
