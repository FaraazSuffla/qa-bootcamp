Welcome to your **QA Bootcamp Workspace**. Your vault is wired directly to **Antigravity CLI** via `AGENTS.md`, turning `03-My-Workspace/Current-Submission.md` into an interactive workbook that auto-grades, archives artifacts, and builds your wiki as you progress.

---

## 1. Essential Obsidian Controls
> [!info] Workspace Setup
> - **Stay in Live Preview (`Ctrl + E`):** Reading mode is read-only. Keep `Current-Submission.md` in **Live Preview** (pencil icon in the top-right) so callouts stay styled while letting you click and type directly under **My Task Answers** and **My Quick Check Answers**.
> - **Split Pane for Wiki Notes (`Ctrl + Click`):** Hold `Ctrl` and click any `[[Wiki Link]]` inside a lesson to open its definition side-by-side without losing your place.
> - **Quick Switcher (`Ctrl + O`):** Jump instantly to `Current-Submission`, `Roadmap`, or any concept note.

---

## 2. Launching Antigravity CLI
1. Open your terminal (PowerShell or Windows Terminal) and move into your vault folder:
   ```powershell
   cd "\$HOME\Documents\QA-Bootcamp"
   ```
2. Start Antigravity CLI:
   ```powershell
   agy
   ```
   *(Tip: Snap Obsidian to the left half of your screen and your terminal running `agy` to the right half.)*

---

## 3. Your Antigravity CLI Command Cheat Sheet
Because `AGENTS.md` is loaded automatically on startup, you only need short trigger commands in the terminal:

| Command / Prompt | What Antigravity CLI Automatically Does |
| :--- | :--- |
| **`go`** *(or `start`)* | Reads `00-Dashboard/Roadmap.md` + your active Sprint, then loads the next **Interactive Lesson** directly into `03-My-Workspace/Current-Submission.md`. |
| **`Review my submission`** | Grades your answers in `Current-Submission.md`, appends the review to `01-Active-Sprints/`, archives artifacts into `03-My-Workspace/`, logs Q&As to `06-Interview-Prep/Question-Bank.md`, logs missed edge cases to `05-Portfolio-Milestones/Mistakes-And-Edge-Cases.md`, auto-builds `04-Concepts-Wiki/` notes, and loads the next lesson. |
| **`Next lesson`** | Advances to the next micro-lesson if you need to move forward without a formal submission review. |
| **`Give me a hint without spoilers`** | Unblocks you on the **Hands-On Task** while keeping the full solution hidden. |
| **`Quiz me on today's lesson`** | Runs a rapid-fire Senior QA interview drill based on your current Sprint. |

---

## 4. Your 4-Step Daily Learning Loop
1. **Launch & Load (`go`)**
   - Type `go` in Antigravity CLI, then open `03-My-Workspace/Current-Submission.md` in Obsidian (**Live Preview**).
2. **Read & Walk Through (Blue & Green Cards)**
   - Read **1. Concept** (clicking any `[[Wiki Links]]` you don't know yet), then follow **2. Step-by-Step Walkthrough** and check off each `- [ ]` step as you perform it.
3. **Do the Hands-On Task & Quick Check (Yellow & Red Cards)**
   - Type your work directly under **### My Task Answers** and **### My Quick Check Answers** inside `Current-Submission.md`. Do not ask for the answer first.
4. **Submit & Auto-Archive (`Review my submission`)**
   - Type `Review my submission` in Antigravity CLI. Read the Senior Engineer feedback, check any newly generated `04-Concepts-Wiki/` pages, and tackle any remedial drill if added.

---

## 5. Rules for Maximum Results
- **Type in Your Own Words:** Avoid copy-pasting from the walkthrough. Writing explanations from scratch exposes gaps immediately.
- **Think Like a Breaker:** Always test boundary conditionsâ€”empty inputs, huge strings, negative numbers, special characters, and double-clicks.
- **5-Minute Warmup:** Skim `05-Portfolio-Milestones/Mistakes-And-Edge-Cases.md` before typing `go` each day so you never repeat the same mistake twice.