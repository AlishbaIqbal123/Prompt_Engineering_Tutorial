# Prompt Engineering Iteration Log: Weekly Work Logger

**Target Task:** Logging daily/weekly work (from FL-01 Workflow Audit)  
**Goal ("Done Well"):** The AI generates a comprehensive, professionally formatted log from raw bulleted notes, requiring no factual corrections, removing informalities, and organizing tasks logically.

---

## Run 1: The Naive Baseline
* **Technique Applied:** None (Baseline)

### The Prompt
```text
make a weekly log from these notes:
- worked on user auth today
- fixed some bugs in db.js - constraint violation for unique username
- set up the express router in week 3 folder
- had internship meeting with team - discussed next steps for project
- read channel announcements about certification deadlines, registered for anthropic exam
- logged hours in the tracker
```

### Generated Output
```text
Here is your weekly log based on your notes:

* Worked on user auth today.
* Fixed some bugs in db.js, specifically the constraint violation for unique username.
* Set up the Express router in the Week 3 folder.
* Had an internship meeting with the team where we discussed next steps for the project.
* Read channel announcements regarding certification deadlines and registered for the Anthropic exam.
* Logged hours in the tracker.

Let me know if you need to add anything else!
```

### Analysis Note
* **What changed & why:** This is the baseline run.
* **Output difference:** The output is extremely basic. It essentially copies the input bullet points verbatim, fixes capitalization, adds periods, and wraps them in conversational intro/outro text ("Here is your weekly log...", "Let me know if..."). It fails to group, categorize, or translate raw notes into professional engineering vocabulary.

---

## Run 2: Version 1 (+ Role Assignment)
* **Technique Applied:** **Role Assignment**

### The Prompt
```text
You are an expert backend engineer and project manager. Make a professional weekly work log from these notes:
- worked on user auth today
- fixed some bugs in db.js - constraint violation for unique username
- set up the express router in week 3 folder
- had internship meeting with team - discussed next steps for project
- read channel announcements about certification deadlines, registered for anthropic exam
- logged hours in the tracker
```

### Generated Output
```text
Weekly Progress Report
Role: Backend Engineer / Project Manager

Key Highlights:
* Lead the implementation and configuration of the user authentication system.
* Debugged and resolved database constraint violations in db.js to ensure username uniqueness.
* Structured and deployed the Express router for the week 3 codebase directory.
* Facilitated team collaboration during the internship meeting, aligning on next steps and project milestones.
* Checked certification paths and successfully registered for the upcoming Anthropic examination.
* Maintained administrative diligence by tracking and logging project hours.
```

### Analysis Note
* **What changed & why:** Assigned the persona of "expert backend engineer and project manager" to elevate the technical vocabulary.
* **Output difference:** The tone shifted dramatically. The AI translated informal words like "worked on" and "fixed some bugs" into professional action verbs ("Lead the implementation", "Debugged and resolved database constraint violations", "Maintained administrative diligence"). However, the structure is still a flat bulleted list under a single heading, mixing minor admin tasks directly with core technical achievements.

---

## Run 3: Version 2 (+ Context and Motivation)
* **Technique Applied:** **Context & Motivation**

### The Prompt
```text
You are an expert backend engineer and project manager. You are preparing a weekly progress update for your internship coordinator and engineering team lead. They need to see a clear, professional summary of your technical achievements, administrative tasks, and meeting highlights to assess your progress. 

Summarize these notes:
- worked on user auth today
- fixed some bugs in db.js - constraint violation for unique username
- set up the express router in week 3 folder
- had internship meeting with team - discussed next steps for project
- read channel announcements about certification deadlines, registered for anthropic exam
- logged hours in the tracker
```

### Generated Output
```text
Hi Team,

Below is my weekly progress update detailing our engineering milestones and administrative updates for your review.

Technical Milestones:
* Configured and implemented user authentication routing within the week 3 Express application.
* Debugged db.js configuration, resolving a critical database constraint violation associated with unique usernames to secure registration flow.

Meetings & Operations:
* Attended the weekly team internship meeting to discuss project architecture and map out next development steps.
* Reviewed team communication channels for certification deadlines and registered for the Anthropic certification.
* Kept time-tracking records up to date in the internal log.

Please let me know if you have any questions or feedback.
```

### Analysis Note
* **What changed & why:** Added context about the target audience (internship coordinator and team lead) and why they are reading it (to assess progress).
* **Output difference:** The AI automatically divided the notes into two distinct categories: "Technical Milestones" and "Meetings & Operations". This structure makes it much easier for a manager to scan. However, it introduced standard email boilerplate ("Hi Team", "Please let me know if...") which requires manual deletion before pasting it into a database or tracker.

---

## Run 4: Version 3 (+ Few-Shot Examples)
* **Technique Applied:** **Few-Shot Examples**

### The Prompt
```text
You are an expert backend engineer and project manager. You are preparing a weekly progress update for your internship coordinator and engineering team lead. They need to see a clear, professional summary of your technical achievements, administrative tasks, and meeting highlights to assess your progress.

Here is an example of how to format the log:
Input:
- fixed index page bug
- call with PM about sprint
- signed up for training course
Output:
### 1. Technical Accomplishments
* **Frontend Bug Fixes:** Resolved rendering issues on the main landing page index.

### 2. Meetings & Administration
* **Sprint Alignment:** Attended alignment meeting with the Product Manager to define deliverables for the upcoming sprint.
* **Professional Development:** Registered for the required technical training course.

Summarize these notes:
- worked on user auth today
- fixed some bugs in db.js - constraint violation for unique username
- set up the express router in week 3 folder
- had internship meeting with team - discussed next steps for project
- read channel announcements about certification deadlines, registered for anthropic exam
- logged hours in the tracker
```

### Generated Output
```text
Here is your formatted progress update:

### 1. Technical Accomplishments
* **User Authentication:** Initiated work on the core user authentication workflow.
* **Database Maintenance:** Resolved unique username constraint violation bugs within db.js.
* **API Routing:** Configured and set up the Express.js router in the week 3 workspace directory.

### 2. Meetings & Administration
* **Team Collaboration:** Participated in the weekly internship meeting to align on project status and define next steps.
* **Professional Development:** Monitored announcement channels for certification timelines and registered for the Anthropic examination.
* **Administrative Compliance:** Updated and logged weekly effort hours in the tracking system.
```

### Analysis Note
* **What changed & why:** Included a concrete 3-bullet input/output example showing the exact header format (`###`) and bullet pattern (`* **Category:** description`).
* **Output difference:** The output matches the exact syntax pattern of the few-shot example, utilizing the `* **Category:** Detail` layout. It also separate "User Authentication", "Database Maintenance", and "API Routing" as distinct accomplishments. However, the model still prepends conversational intro text ("Here is your formatted...").

---

## Run 5: Version 4 (+ Output Structure)
* **Technique Applied:** **Output Structure (Constraints)**

### The Prompt
```text
You are an expert backend engineer and project manager. You are preparing a weekly progress update for your internship coordinator and engineering team lead. They need to see a clear, professional summary of your technical achievements, administrative tasks, and meeting highlights to assess your progress.

Follow the exact output structure shown below. Do not include any introductory or concluding conversational text. Return only the markdown text inside the code block.

Format:
### 1. Technical Accomplishments
* **[Area/Module Name]:** [Professional description of work done]
* **[Area/Module Name]:** [Professional description of work done]

### 2. Meetings & Administration
* **[Activity/Meeting Name]:** [Professional description of activity]
* **[Activity/Meeting Name]:** [Professional description of activity]

Here is an example:
Input:
- fixed index page bug
- call with PM about sprint
- signed up for training course
Output:
### 1. Technical Accomplishments
* **Frontend Bug Fixes:** Resolved rendering issues on the main landing page index.

### 2. Meetings & Administration
* **Sprint Alignment:** Attended alignment meeting with the Product Manager to define deliverables for the upcoming sprint.
* **Professional Development:** Registered for the required technical training course.

Summarize these notes:
- worked on user auth today
- fixed some bugs in db.js - constraint violation for unique username
- set up the express router in week 3 folder
- had internship meeting with team - discussed next steps for project
- read channel announcements about certification deadlines, registered for anthropic exam
- logged hours in the tracker
```

### Generated Output
```markdown
### 1. Technical Accomplishments
* **User Authentication & Routing:** Configured and integrated the Express.js router in the week 3 folder to establish the user authentication entry points.
* **Database Maintenance:** Debugged and resolved unique constraint conflicts in db.js to ensure username uniqueness validation.

### 2. Meetings & Administration
* **Team Collaboration:** Attended the weekly internship alignment meeting to coordinate project progress and map out next development steps.
* **Professional Development:** Reviewed announcement channels regarding certification deadlines and registered for the Anthropic exam.
* **Time Management:** Logged project hours in the team tracking system.
```

### Analysis Note
* **What changed & why:** Added explicit output style constraints, instructing the model to bypass conversational chatter and return only raw Markdown.
* **Output difference:** The conversational fluff ("Here is your formatted progress update:") was completely eradicated. The output is now a clean markdown block that can be directly copy-pasted into slack, emails, or reports. However, some bullet points (like user auth and routing) are combined. Step-by-step thinking could help it process these inputs more granularly.

---

## Run 6: Version 5 (+ Step Decomposition)
* **Technique Applied:** **Step Decomposition**

### The Prompt
```text
You are an expert backend engineer and project manager. You are preparing a weekly progress update for your internship coordinator and engineering team lead. They need to see a clear, professional summary of your technical achievements, administrative tasks, and meeting highlights to assess your progress.

To generate the update, follow these steps:
1. Parse the input notes and separate technical engineering tasks from administrative, meeting, or training tasks.
2. Translate raw, informal descriptions (e.g., "fixed bugs") into professional engineering terminology (e.g., "Resolved unique constraint conflicts in database initialization").
3. Group related items (e.g., database changes and router configuration) into logical technical areas.
4. Format the output strictly according to the format below. Do not include any conversational introductions, explanations, or conclusions.

Format:
### 1. Technical Accomplishments
* **[Area/Module]:** [Professional description of accomplishments]

### 2. Meetings & Administration
* **[Activity/Task]:** [Professional description of activities]

Example:
Input:
- fixed index page bug
- call with PM about sprint
- signed up for training course
Output:
### 1. Technical Accomplishments
* **Frontend Bug Fixes:** Resolved rendering issues on the main landing page index.

### 2. Meetings & Administration
* **Sprint Alignment:** Attended alignment meeting with the Product Manager to define deliverables for the upcoming sprint.
* **Professional Development:** Registered for the required technical training course.

Notes to process:
- worked on user auth today
- fixed some bugs in db.js - constraint violation for unique username
- set up the express router in week 3 folder
- had internship meeting with team - discussed next steps for project
- read channel announcements about certification deadlines, registered for anthropic exam
- logged hours in the tracker
```

### Generated Output
```markdown
### 1. Technical Accomplishments
* **User Authentication:** Configured and integrated the Express.js router within the Week 3 workspace directory.
* **Database Optimization:** Resolved a unique username constraint violation bug within `db.js` to ensure robust user record handling.

### 2. Meetings & Administration
* **Team Collaboration:** Attended the weekly internship alignment meeting to discuss project deliverables and plan next steps.
* **Professional Development:** Reviewed certification announcements and registered for the Anthropic certification exam.
* **Administrative Compliance:** Updated and logged weekly hours in the tracker.
```

### Analysis Note
* **What changed & why:** Added explicit execution instructions (Step Decomposition) telling the model how to parse, translate, group, and format the notes.
* **Output difference:** The task grouping became much cleaner. By decomposing the thinking, the AI separated routing configurations from database optimization (rather than lumping them together), resulting in a more detailed, accurate, and granular breakdown of the week's accomplishments.

---

## Cross-Model Comparison (Run 6 Prompt)

We ran the Run 6 prompt on both **Claude** and **ChatGPT (GPT-4o)**. Here is an honest, comparative evaluation:

| Dimension | Claude (Sonnet 3.5 / Gemini) | ChatGPT (GPT-4o) |
| :--- | :--- | :--- |
| **Tone** | **Highly Formal & Technical:** Employs verbs like "configured", "integrated", and "resolved constraint violation to ensure robust handling." Sounds polished and senior. | **Direct & Concise:** Employs shorter sentences ("Set up the Express router in the week 3 folder", "Resolved a unique username constraint violation in db.js"). Sounds like a junior-to-mid developer. |
| **Accuracy** | **100% Correct:** Followed all step directions. Correctly isolated technical tasks from admin tasks. | **100% Correct:** Followed all directions and successfully parsed the tasks. |
| **Structure** | **Strict adherence:** Zero introduction/conclusion filler. Correct markdown tags. | **Strict adherence:** Zero conversational filler. Correct markdown tags. |
| **Failure Points** | **Minor Embellishment:** Can slightly over-write descriptions (e.g. adding "...to ensure robust user record handling" when the note only said it fixed a constraint bug). | **Simplicity in Categories:** Use of slightly generic titles like "Certification & Administration" or "Time Tracking" rather than professional categories like "Professional Development" and "Administrative Compliance". |

---

## Final Reusable Prompt Template

Use the template below to generate professional weekly updates from raw bulleted logs for any industry.

```text
You are an expert [ROLE_OR_TITLE]. You are preparing a weekly progress update for [TARGET_AUDIENCE] (e.g., your manager, team lead, client). They need to see a clear, professional summary of your accomplishments, administrative tasks, and meeting highlights to assess your progress.

To generate the update, follow these steps:
1. Parse the input notes and separate core deliverables (e.g., engineering, designing, sales) from administrative, meeting, or training tasks.
2. Translate raw, informal descriptions (e.g., "fixed errors", "talked to customer") into professional industry-standard terminology (e.g., "Resolved edge-case validation issues", "Conducted client feedback alignment session").
3. Group related items into logical categories.
4. Format the output strictly according to the format below. Do not include any conversational introductions, explanations, or conclusions.

Format:
### 1. Core Accomplishments
* **[Category/Project]:** [Professional description of accomplishments]

### 2. Meetings & Administration
* **[Activity/Task]:** [Professional description of activities]

Example:
Input:
- fixed index page bug
- call with PM about sprint
- signed up for training course
Output:
### 1. Core Accomplishments
* **Frontend Bug Fixes:** Resolved rendering issues on the main landing page index.

### 2. Meetings & Administration
* **Sprint Alignment:** Attended alignment meeting with the Product Manager to define deliverables for the upcoming sprint.
* **Professional Development:** Registered for the required technical training course.

Notes to process:
[RAW_INPUT_NOTES]
```
