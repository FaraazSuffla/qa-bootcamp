# Interactive Lesson 1.1.3: Reading User Stories and Spotting Ambiguity
**Epic:** Epic 1: The QA Mindset and Manual Testing Foundations | **Sprint:** 1.1: Risk and Requirements | **Status:** In Progress

> [!info]+ 1. Concept (15–20 mins)
> In Agile teams, requirements rarely arrive as 50-page specification documents. Instead, they arrive as **[[User Story|User Stories]]**, usually written in this template:
> > *"As a **[user role]**, I want **[action/feature]**, so that **[business value]**."*
>
> Product Managers write user stories around the **"happy path"** (when everything goes right). A great QA engineer reads between the lines using [[Shift-Left Testing]] to spot **ambiguity** (anything left unstated that could cause a developer to guess wrong or skip an edge case).
>
> Whenever you read a [[User Story]], scan it through **5 QA Question Lenses**:
> 1. **Inputs and Boundaries:** What characters, formats, and min/max lengths or numbers are allowed? (e.g., Can `Age` be `0`, `-5`, or `999`?)
> 2. **Required vs. Optional:** Which fields are mandatory, and how does the UI tell the user?
> 3. **Error and Edge States:** What exact error message appears on invalid input? What happens on duplicate entries or empty states?
> 4. **Permissions and Roles:** Who is allowed to create, edit, search, or delete records?
> 5. **System and Persistence:** What happens right after submitting (modal closes, page refreshes, toast notification, data saved)?
>
> **Pro Tip (How Senior QAs Ask):** Instead of dictating *"Fix Age,"* offer concrete options: *"Should Age accept only integers between 18 and 100, and what error message should show if someone enters `0` or `-1`?"*

> [!example]+ 2. Step-by-Step Walkthrough (30–45 mins)
> Let's examine a real data-entry and search feature on DemoQA and reverse-engineer the missing rules.
> - [ ] Step 1: Open **Google Chrome** and go to [DemoQA Web Tables](https://demoqa.com/webtables).
> - [ ] Step 2: Click the **Add** button to open the **Registration Form** modal (`First Name`, `Last Name`, `Email`, `Age`, `Salary`, `Department`).
> - [ ] Step 3: Press `F12` to open **Chrome DevTools**, inspect the **Age** and **Salary** inputs (`Ctrl+Shift+C`), and look at their HTML attributes (like `maxlength` or `pattern`).
> - [ ] Step 4: Try submitting valid-looking edge values: enter `0` or `99` in **Age**, or `0` in **Salary**, or try adding a **duplicate** employee with the exact same First Name, Last Name, and Email as an existing row. Observe what happens!
> - [ ] Step 5: Close or submit the modal, then test the **Type to search** box at the top right. Try searching a partial name (e.g., `cie`), uppercase vs. lowercase (`CIERRA`), a number (like `39` for Age), or spaces (`   `).
> - [ ] Step 6: Notice also the **Edit** (pencil) and **Delete** (trash) icons on each row. Does deleting ask for confirmation first, or delete immediately?

> [!todo]+ 3. Hands-On Task (45–60 mins)
> Imagine your Product Manager hands you this vague **User Story** in Sprint Refinement for a new internal tool modeled after [DemoQA Web Tables](https://demoqa.com/webtables):
>
> > **User Story:** *"As an HR Admin, I want to add new employees to the directory and search for them by keyword, so that I can quickly find and manage staff records."*
>
> Put on your Senior QA hat and complete both parts in **My Task Answers**:
> 1. **Spot 4 Ambiguities (Across Different Lenses):** Identify **4 specific gaps or missing rules** in this story (covering areas like **Age**, **Salary**, **Email / Duplicate Records**, **Search**, or **Delete**). For **each** of the 4 gaps, write:
>    - **The Gap / Ambiguity** (what the story forgot to define)
>    - **Your Collaborative Question** for the PM/Developer (phrase it as a clear question with concrete options, rather than telling them what to do)
>    - **Specific Risk (`Likelihood × Impact`)** if left undefined
> 2. **Concrete Pre-Dev Business Rules:** Write **3 concrete, testable business rules** (with exact boundaries, formats, or behaviors, not generic labels) that the team must agree on *before* coding starts.

### ✍️ My Task Answers
*(Type your answers below)*
- **1. Spot 4 Ambiguities:**
  1. **Gap:** 
     - **Question:** 
     - **Risk (Likelihood × Impact):** 
  2. **Gap:** 
     - **Question:** 
     - **Risk (Likelihood × Impact):** 
  3. **Gap:** 
     - **Question:** 
     - **Risk (Likelihood × Impact):** 
  4. **Gap:** 
     - **Question:** 
     - **Risk (Likelihood × Impact):** 
- **2. Concrete Pre-Dev Business Rules:**
  1. 
  2. 
  3. 

> [!question]+ 4. Quick Check (Interview Prep)
> **Q1:** *"A Product Manager hands you a User Story that says: 'As a user, I want to upload a profile picture so my account feels personalized.' What 3 clarifying questions do you ask before sprint planning ends?"*
> **Q2:** *"What is the difference between a 'happy path' and an 'edge case' in a user story, and why do developers sometimes miss edge cases?"*

### ✍️ My Quick Check Answers
- **A1:** 
- **A2:** 
