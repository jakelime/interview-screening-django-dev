# Interview Screenining Questions

To screen Developers for Django project.

Here is a printable scoring rubric for your screening round. This is designed to help you quickly categorize answers into **Junior (1-2)**, **Mid-Level (3-4)**, or **Senior (5)** territory.

**Scoring Guide:**

- **1-2 (Poor):** Lacks fundamental understanding or suggests dangerous practices.
- **3-4 (Passable):** Gives the textbook answer; knows "how" but maybe not "why."
- **5 (Excellent):** Discusses trade-offs, edge cases, and architectural implications.

---

### **Django Developer Screening Scorecard**

#### **1. Database Performance (The N+1 Problem)**

- **Question:** Explain the N+1 problem. How do you fix it?
- **[1-2] Poor:** Doesn't know the term or thinks caching is the primary fix.
- **[3-4] Mid:** Explains the loop issue correctly. Mentions using `select_related`.
- **[5] Senior:** Distinguishes between `select_related` (SQL JOINs for FK) and `prefetch_related` (Python-level joins for M2M). Mentions using `django-debug-toolbar` or `silk` to audit queries.

#### **2. Architecture (Business Logic)**

- **Question:** Where does business logic belong? (Views vs Models vs Others)
- **[1-2] Poor:** "I put everything in the Views" or "I put it in the Templates."
- **[3-4] Mid:** Advocates for "Fat Models, Skinny Views" or Custom Managers.
- **[5] Senior:** Discusses the limits of Fat Models (they get messy too). Suggests a **Service Layer** (services.py) or "Selectors" to decouple logic from the framework, making code testable and reusable.

#### **3. Data Integrity (Transactions)**

- **Question:** How do you handle multi-model updates where one failure requires a total rollback?
- **[1-2] Poor:** Suggests manually deleting the first object if the second fails.
- **[3-4] Mid:** Mentions `transaction.atomic()`.
- **[5] Senior:** Mentions `transaction.atomic()` **AND** brings up `select_for_update` (row locking) to prevent race conditions during the transaction.

#### **4. Signals vs. Explicit Calls**

- **Question:** When do you use Signals vs. overriding `.save()`?
- **[1-2] Poor:** Uses Signals for everything because they are "cleaner."
- **[3-4] Mid:** Prefers `.save()` for simplicity, uses Signals for external things (like sending emails).
- **[5] Senior:** Acknowledges Signals make debugging hard ("action at a distance"). Strongly prefers explicit Service methods over `.save()` overrides. Mentions that bulk operations (like `bulk_create`) bypass signals and `.save()` entirely.

#### **5. Middleware**

- **Question:** What is Middleware and give a use-case?
- **[1-2] Poor:** Can't define it or confuses it with a Decorator.
- **[3-4] Mid:** Defines it as the "wrapper" around requests. Example: Authentication or simple logging.
- **[5] Senior:** Detailed example: Exception handling, tenant schemas, or manipulating headers/cookies globally. Mentions the order of execution (Request vs Response phase).

#### **6. Async Tasks**

- **Question:** Handling a 5-minute CSV upload?
- **[1-2] Poor:** "Increase the timeout settings in Nginx/Gunicorn."
- **[3-4] Mid:** "Use Celery."
- **[5] Senior:** Discusses the architecture: Web server accepts request -> Pushes ID to Redis -> Celery Worker picks it up -> Frontend polls for status or uses WebSockets to get the result.

#### **7. Migrations in Production**

- **Question:** Handling risky migrations (e.g., adding a column to a large table)?
- **[1-2] Poor:** "Just run migrate during the night."
- **[3-4] Mid:** Mentions checking for table locks or non-nullable defaults.
- **[5] Senior:** Discusses **Backward Compatibility**. (e.g., Add column as nullable -> Code writes to both -> Backfill old data -> Change to non-null -> Remove old column).

#### **8. Testing**

- **Question:** Fixtures vs. Factories?
- **[1-2] Poor:** "I just use the local database" or "I don't write many tests."
- **[3-4] Mid:** Uses Django Fixtures but complains about maintaining them.
- **[5] Senior:** Strong advocate for `factory_boy`. Explains that Fixtures are brittle and bypass `.save()` logic. Mentions `mock` for external APIs (Stripe, AWS) to avoid network calls.

#### **9. Race Conditions**

- **Question:** `post.views += 1`... why is this bad?
- **[1-2] Poor:** "It's fine" or "It's slow."
- **[3-4] Mid:** Identifies the race condition. Suggests `F()` expressions.
- **[5] Senior:** Suggests `F()` expressions or `update()` query. Can explain the SQL difference (`UPDATE table SET views = views + 1` vs `UPDATE table SET views = 11`).

#### **10. DRF Performance**

- **Question:** `SerializerMethodField` vs. `annotate`?
- **[1-2] Poor:** Uses `SerializerMethodField` for everything because it's flexible.
- **[3-4] Mid:** Knows MethodField is slower but uses it often.
- **[5] Senior:** Avoids MethodField in ListViews. Uses `queryset.annotate()` to calculate data in the DB so the serializer just maps a pre-calculated field.

---

### **Total Score Interpretation**

- **0 - 25:** **Junior/Novice.** (Likely needs heavy mentorship. High risk for your ERP project).
- **26 - 39:** **Mid-Level.** (Can build features independently but needs code review on architecture).
- **40 - 50:** **Senior.** (Can lead the architecture of your EngineStream/Envis modules and handle scaling).

**Next Step:** Would you like me to write a **coding challenge** (e.g., a small "take-home" assignment) relevant to your ERP system that they can do in 1-2 hours?

For a mid-to-senior role, you want to avoid asking them to recite definitions (e.g., "What is the Singleton pattern?"). Instead, present a **scenario** and see if they reach for the right pattern to solve it.

Here are 6 general coding questions focused on design patterns, tailored for a Python/Web environment.

### 1. The Strategy Pattern (Behavioral)

**Scenario:** "Imagine our ERP system needs to calculate 'Repair Costs' differently depending on the customer type (Government vs. Private) and the Engine Model. We might add 10 new calculation methods next year. How would you design this to avoid a massive `if/elif/else` block?"

- **The Answer:** They should describe creating a common interface (or base class) for a `CostCalculator`, with different subclasses for each strategy (`GovernmentCostStrategy`, `PrivateCostStrategy`). The main code just calls `.calculate()`, unaware of which specific strategy is running.
- **Seniority Indicator:**
- **Junior:** "I'd just use a really long `if/else` function."
- **Senior:** Explicitly names the **Strategy Pattern**. They might also mention using a "Factory" to pick the right strategy at runtime based on the input data.

### 2. The Adapter Pattern (Structural)

**Scenario:** "We need to integrate a legacy inventory system that returns XML, and a modern supplier API that returns JSON. We want our main application to treat them exactly the same way. How do you structure this?"

- **The Answer:** Build an **Adapter** for each external service. The main app expects a standard format (e.g., a Python Dictionary with specific keys). The Adapter’s job is to take the messy XML/JSON and convert it into that standard format before the main app sees it.
- **Seniority Indicator:**
- **Mid:** "I would write a function to parse the XML."
- **Senior:** Talks about creating a standard "Interface" that both adapters must adhere to. They focus on **isolating the messy code** so it doesn't pollute the main business logic.

### 3. The Decorator Pattern (Python Specifics)

**Scenario:** "I have five different functions that export data. I want to add a feature where _all_ of them log the time they started and finished, without rewriting the code inside the functions themselves. How do I do that?"

- **The Answer:** Use a Python **Decorator** (`@log_time`). This wraps the original function, executes code before/after it runs, and returns the result.
- **Seniority Indicator:**
- **Mid:** "I would copy-paste the logging code into the start and end of every function." (Red flag).
- **Senior:** writes a quick `@decorator` example on the whiteboard. They might mention `functools.wraps` to preserve the original function's metadata (name, docstring).

### 4. The Singleton Pattern (The Python Twist)

**Scenario:** "We need a global configuration object that is loaded once from a file and shared across the entire application. How do you implement the Singleton pattern in Python?"

- **The Answer:** The "trick" here is that **Python modules are Singletons by default**. If you import `config.py` in ten different places, Python only executes the file once and shares the same instance. You usually don't need a complex Java-style Singleton class.
- **Seniority Indicator:**
- **Junior:** tries to write a complex Java-style class with `__new__` and instance checks (not wrong, but un-Pythonic).
- **Senior:** "I’d just create a module with the variables. Python handles the single-instance logic for me."

### 5. Dependency Injection (Architectural)

**Scenario:** "We are writing a function that sends an email to a customer. For unit testing, we don't want to actually send emails. How do we design the function so it's easy to swap the 'Real Email Sender' for a 'Fake/Mock Email Sender'?"

- **The Answer:** Instead of `importing` the email sender _inside_ the function (hard-coding), you pass the email sender _into_ the function as an argument. This is **Dependency Injection**.
- **Seniority Indicator:**
- **Mid:** "I would use a library like `unittest.mock` to patch the import." (This is valid for testing, but DI is better for design).
- **Senior:** "I would pass the `email_service` as a parameter to the class constructor. That way, in production I pass the real one, and in tests I pass a dummy one."

### 6. The Observer/Pub-Sub Pattern

**Scenario:** "When a new 'Work Order' is created, we need to: 1) Email the manager, 2) Update the inventory, and 3) Log an activity feed. We might add more steps later. How do we do this without making the 'create work order' function 500 lines long?"

- **The Answer:** Use the **Observer Pattern** (or Pub/Sub). The create function simply broadcasts an event: `"Work Order Created"`. Other parts of the system "listen" for that event and react. In Django, this is exactly what **Signals** are.
- **Seniority Indicator:**
- **Mid:** Suggests calling three different functions sequentially.
- **Senior:** Highlights the benefit of **decoupling**—the Work Order system doesn't need to know that the Email system exists. They just broadcast the message.

### Quick Grading Cheat Sheet

| Question      | Junior / Red Flag                                | Mid-Level                            | Senior                                                   |
| ------------- | ------------------------------------------------ | ------------------------------------ | -------------------------------------------------------- |
| **Strategy**  | Huge `if/else` chains.                           | Subclasses, but tightly coupled.     | "Strategy Pattern," Composition over Inheritance.        |
| **Adapter**   | Modifies core logic to handle XML/JSON directly. | Writes conversion functions.         | Defines a strict Interface; isolates external messiness. |
| **Decorator** | Copy-pastes code.                                | Knows `@syntax` but can't write one. | Mentions `functools.wraps`, can write one easily.        |
| **Singleton** | Creates global variables loosely.                | Writes complex Class logic.          | "Python modules are Singletons."                         |
| **DI**        | Hard-codes imports inside functions.             | Mocks imports during tests.          | Injects dependencies via `__init__` or arguments.        |
| **Observer**  | Chains function calls (A calls B, B calls C).    | Uses Signals/Events.                 | Discusses "Decoupling" and event payloads.               |

### Next Step

Since you are hiring for a "Full Stack" (Gen AI) role as well, would you like a few questions regarding **System Design** (e.g., "How would you design a Chatbot API that remembers context?") to cover the AI/LLM side of things?
