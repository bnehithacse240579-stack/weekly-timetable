Product Requirements Document: Custom Timetable Editor
Document status: Proposed  
Version: 1.0  
Target repository: weekly-timetable  
Technology: HTML, CSS, JavaScript, and browser localStorage  
Estimated delivery: 4 weeks  

1. Product overview
Current product
The repository currently contains:

index.html, which statically renders a Monday–Saturday timetable.
A fixed schedule hard-coded in HTML.
A Jenkinsfile that logs build stages, checks whether index.html exists, and archives the HTML file.
No JavaScript, CSS file, backend, database, editing interface, or persistence.
The existing timetable is:

Day	9–10 AM	10–11 AM	11–12 PM	12–1 PM
Monday	Java	DBMS	OS	Lunch
Tuesday	Python	Java	CN	Lunch
Wednesday	DBMS	OS	Java	Lunch
Thursday	CN	Python	DBMS	Lunch
Friday	OS	Java	Python	Lunch
Saturday	Lab	Lab	Sports	Lunch
Proposed product
The Custom Timetable Editor will convert the static timetable into a browser-based, data-driven application.

Users will be able to:

View the timetable.
Add subject or activity entries.
Edit existing entries.
Delete entries.
Save changes locally.
Reload the browser and retain saved changes.
Reset the timetable to the existing default schedule.
The implementation will use beginner-friendly HTML, CSS, JavaScript, and browser localStorage. It will not require a backend or database.

---

2. Problem statement
The timetable currently cannot be changed through the interface. Every schedule update requires editing the HTML markup directly.

This creates several problems:

Non-technical users cannot customize the timetable.
There is no way to remove or replace a subject from the browser.
Custom schedules do not persist across page reloads.
The schedule cannot support multiple user preferences.
Changes cannot be made without manually editing index.html.
The proposed editor provides an accessible interface for maintaining a personal timetable while remaining compatible with the existing static project.

---

3. Product goals and objectives
Primary goals
Allow users to customize timetable entries from the browser.
Preserve the existing Monday–Saturday schedule as the default.
Persist the customized schedule with localStorage.
Keep the implementation suitable for an introductory HTML, CSS, and JavaScript project.
Objectives
Enable users to add, edit, and delete schedule entries.
Prevent invalid or empty required values.
Render all saved data in a readable responsive table.
Provide a clear reset action.
Give users immediate success and error feedback.
Preserve a usable static timetable when JavaScript or saved data is unavailable.
Measurable outcomes
90% of test participants can change a subject and save it without assistance.
Saved entries remain available after browser refresh.
100% of tested invalid entries are rejected or corrected.
The editor does not require a backend or server-side service.
The original default timetable remains the fallback schedule.
---

4. Target users and personas
Persona 1: Student
Name: Arjun  
Needs: A personal timetable that is easy to view and update.  
Pain point: Schedule changes require modifying HTML.  
Goals: Change subjects, replace activities, and review the timetable on a mobile device.

Persona 2: Beginner timetable administrator
Name: Meera  
Needs: A simple tool for presenting and updating a fixed student schedule.  
Pain point: HTML table markup is difficult for non-technical users to maintain.  
Goals: Update timetable entries without learning the full page structure.

Persona 3: Course instructor
Name: Dr. Rao  
Needs: A quick way to correct or adjust an upcoming timetable.  
Pain point: The existing schedule is hard-coded.  
Goals: Reset, edit, and display the schedule before class.

Persona 4: Developer or Jenkins maintainer
Name: Neha  
Needs: A small feature that can be reviewed and deployed through the existing static Jenkins setup.  
Pain point: Dynamic behavior might introduce a backend or build dependency.  
Goals: Keep the editor dependency-free and easy to deploy.

---

5. User stories
Viewing
As a student, I want to see my timetable immediately when I open the page so that I know my schedule.
As a user, I want the existing Monday–Saturday schedule shown by default so that I do not lose the original timetable.
As a mobile user, I want the timetable to remain readable on a narrow screen.
Editing
As a student, I want to edit a subject in a period so that I can correct schedule changes.
As an administrator, I want to enter a new subject or activity so that my timetable reflects current classes.
As a user, I want to delete an entry so that the old activity is no longer shown.
As a user, I want to leave an entry blank when no subject is assigned.
As a user, I want validation feedback so that I know why an entry was not saved.
Persistence
As a student, I want the timetable to remain saved after refresh so that I do not re-enter it.
As a student, I want to reset the timetable to the original schedule so that I can recover from unwanted changes.
As a user, I want a confirmation before reset or deletion so that I do not accidentally lose data.
Export and backup
As a user, I want to export my timetable as JSON so that I can keep a backup.
As a user, I want to import valid JSON so that I can restore a schedule on another browser.
---

6. Functional requirements
FR-1: Default schedule
FR-1.1: The application must display the existing timetable if no saved data exists.
FR-1.2: The default schedule must include Monday through Saturday.
FR-1.3: The default schedule must include 9–10 AM, 10–11 AM, 11–12 PM, and 12–1 PM.
FR-1.4: The default schedule must use the verified existing entries:
Monday: Java, DBMS, OS, Lunch
Tuesday: Python, Java, CN, Lunch
Wednesday: DBMS, OS, Java, Lunch
Thursday: CN, Python, DBMS, Lunch
Friday: OS, Java, Python, Lunch
Saturday: Lab, Lab, Sports, Lunch
FR-2: Table rendering
FR-2.1: The application must render the schedule in an HTML table.
FR-2.2: The table must contain one row for each day.
FR-2.3: The table must contain the day and four period columns.
FR-2.4: The table must update after a subject is added, edited, or deleted.
FR-3: Editing entries
FR-3.1: The user must be able to select a day and period.
FR-3.2: The user must be able to enter or edit a subject or activity.
FR-3.3: Saving must update the selected timetable cell.
FR-3.4: The cell must display the user’s saved value.
FR-3.5: The editor must validate all required fields before saving.
FR-4: Adding entries
FR-4.1: The user must be able to add a subject to an empty timetable cell.
FR-4.2: The subject name must be limited to 50 characters.
FR-4.3: The application must reject whitespace-only names.
FR-4.4: HTML characters must be displayed as text and must not execute.
FR-5: Deleting entries
FR-5.1: The user must be able to clear a selected timetable cell.
FR-5.2: The application must ask for confirmation before deleting or clearing an entry.
FR-5.3: A deleted entry may remain empty or display “Free” depending on the selected UX.
FR-5.4: The deletion must be saved to localStorage if a change is confirmed.
FR-6: Local persistence
FR-6.1: The application must save timetable data in localStorage.
FR-6.2: The application must load saved data on page initialization.
FR-6.3: Saving must require no backend or network connection.
FR-6.4: The application must support browser refresh.
FR-6.5: The application must handle invalid or corrupted saved JSON.
FR-6.6: The application must preserve the default timetable if saved data is unavailable.
FR-7: Reset
FR-7.1: The user must be able to reset the timetable.
FR-7.2: Reset must restore the existing Monday–Saturday default schedule.
FR-7.3: Reset must require confirmation.
FR-7.4: Reset must update the table and stored data.
FR-8: JSON import/export
FR-8.1: The user must be able to download timetable data as a JSON file.
FR-8.2: The user must be able to import a previously exported JSON file.
FR-8.3: The application must validate imported JSON.
FR-8.4: Import must not replace the timetable until validation succeeds.
FR-8.5: Import must require confirmation before overwriting the saved schedule.
FR-9: Feedback
FR-9.1: The application must display success feedback after save, delete, reset, import, and export.
FR-9.2: The application must display field-level validation messages.
FR-9.3: The application must display general error messages for storage or JSON failures.
FR-9.4: Feedback must disappear or remain accessible briefly without blocking the interface.
---

7. Non-functional requirements
Usability
The interface must remain understandable to beginners.
Primary actions must be available on the timetable screen.
Editing must require no more than three user interactions for a normal entry update.
Labels must clearly identify day and period fields.
Performance
Rendering the timetable must complete within 1 second on a modern desktop or mobile browser.
JSON import/export operations must complete within 2 seconds for normal schedule sizes.
The application must not make network requests for schedule operations.
Accessibility
Interactive controls must be keyboard accessible.
Form fields must have associated labels.
Validation errors must be announced to assistive technologies.
Table headers must use semantic HTML and appropriate scope attributes.
The page must support a minimum contrast ratio of 4.5:1 for normal text.
Compatibility
The editor must work in current Chrome, Edge, Firefox, and Safari versions.
The timetable must remain usable at widths down to 320 pixels.
The application must not require a framework or package installation.
Reliability
Invalid localStorage data must not stop the timetable from loading.
Storage failures must produce an understandable message.
The original default schedule must remain available as a fallback.
Security
User-entered timetable values must be rendered through safe DOM methods.
Imported JSON must be validated before use.
The application must not execute user-provided HTML or JavaScript.
Maintainability
Timetable data must be separated from presentation.
JavaScript functions must be divided into small, readable functions.
CSS must be maintained separately from JavaScript logic.
IDs and storage keys must be consistent and documented.
---

8. User journey
The user opens index.html.
The application checks localStorage.
If a saved schedule exists, it validates and loads it.
Otherwise, it loads the existing default timetable.
The timetable appears in the main view.
The user selects the Edit action.
The editor opens with the selected day and period.
The user changes or enters a subject.
The application validates the entry.
The user saves or cancels.
A valid entry updates the timetable and localStorage.
The user reloads the page.
The saved timetable is loaded again.
The user may reset, import, or export the schedule.
Editing an existing subject
Select a timetable cell.
Choose Edit.
Enter a replacement subject.
Click Save.
Confirm the successful update.
Adding a subject
Select an empty or existing cell.
Open the editor.
Enter a subject.
Save the entry.
Deleting a subject
Select the timetable cell.
Choose Clear or Delete.
Confirm the deletion.
The cell becomes empty or displays “Free.”
Save the updated state.
---

9. User workflow diagram using Mermaid
mermaidflowchart TD
    A[Open index.html] --> B{Saved timetable exists?}
    B -->|Yes| C[Read and validate localStorage]
    B -->|No| D[Load default timetable]

    C --> E{Saved data valid?}
    E -->|Yes| F[Render saved timetable]
    E -->|No| G[Show data warning]
    G --> D
    D --> F

    F --> H{Choose action}
    H -->|Edit| I[Open edit form]
    H -->|Clear| J[Confirm deletion]
    H -->|Reset| K[Confirm reset]
    H -->|Export| L[Download JSON]
    H -->|Import| M[Select JSON file]

    I --> N[Enter subject]
    N --> O{Input valid?}
    O -->|No| P[Show validation error]
    P --> N
    O -->|Yes| Q[Save timetable]
    Q --> R[Save to localStorage]
    R --> S[Render timetable]

    J --> T{Confirmed?}
    T -->|Yes| U[Clear selected cell]
    U --> R
    T -->|No| F

    K --> V{Confirmed?}
    V -->|Yes| W[Restore default timetable]
    W --> R
    V -->|No| F

    M --> X[Validate JSON]
    X -->|Valid| Y[Confirm import]
    Y -->|Confirmed| Q
    Y -->|Cancelled| F
    X -->|Invalid| P
---

10. Low-fidelity wireframes for the main screens
Main timetable screen
text+------------------------------------------------------+
| STUDENT WEEKLY TIMETABLE             [Edit] [Reset] |
+------------------------------------------------------+
| Day       | 9-10 AM | 10-11 AM | 11-12 PM | 12-1 PM|
| Monday    | Java    | DBMS     | OS       | Lunch  |
| Tuesday   | Python  | Java     | CN       | Lunch  |
| Wednesday | DBMS    | OS       | Java     | Lunch  |
| Thursday  | CN      | Python   | DBMS     | Lunch  |
| Friday    | OS      | Java     | Python   | Lunch  |
| Saturday  | Lab     | Lab      | Sports   | Lunch  |
+------------------------------------------------------+
| [Export JSON]                         [Import JSON] |
+------------------------------------------------------+

Each timetable value will have an edit affordance:
[ Edit ] [ Clear ]
Edit/add subject dialog
text+------------------------------------------+
| Edit timetable entry                [X] |
+------------------------------------------+
| Day                                     |
| [ Monday                              v] |
|                                         |
| Period                                  |
| [ 9-10 AM                            v] |
|                                         |
| Subject or activity                     |
| [ Java                                ] |
|                                         |
| ! Maximum 50 characters                 |
|                                         |
| [ Clear Entry ]        [ Cancel ] [Save]|
+------------------------------------------+
Reset confirmation
text+------------------------------------------+
| Reset timetable?                        |
+------------------------------------------+
| This will replace your saved schedule   |
| with the original Monday-Saturday       |
| default timetable.                      |
|                                          |
| [ Cancel ]              [Reset timetable]|
+------------------------------------------+
Delete confirmation
text+------------------------------------------+
| Clear timetable entry?                  |
+------------------------------------------+
| Monday - 9-10 AM                         |
| Subject: Java                            |
|                                          |
| [ Cancel ]                     [Clear]  |
+------------------------------------------+
Import confirmation
text+------------------------------------------+
| Import timetable                        |
+------------------------------------------+
| [ Choose JSON file ]                    |
|                                          |
| This will replace the currently saved   |
| timetable.                               |
|                                          |
| [ Cancel ]                     [Import] |
+------------------------------------------+
Mobile view
text+---------------------------+
| STUDENT TIMETABLE         |
| [Edit] [Reset]            |
+---------------------------+
| Monday                    |
| 9-10 AM: Java             |
| 10-11 AM: DBMS            |
| 11-12 PM: OS              |
| 12-1 PM: Lunch            |
+---------------------------+
| Tuesday                   |
| 9-10 AM: Python           |
| 10-11 AM: Java            |
| 11-12 PM: CN              |
| 12-1 PM: Lunch            |
+---------------------------+
| [Export] [Import]         |
+---------------------------+
The wireframes are descriptive and do not represent a final visual design.

---

11. Technical requirements and architecture
Browser-side architecture
textindex.html
  |
  +-- timetable.css
  |
  +-- timetable.js
       |
       +-- Default schedule data
       +-- localStorage operations
       +-- Form and dialog controls
       +-- Table rendering
       +-- Validation
       +-- JSON import/export
Proposed files
textweekly-timetable/
|-- index.html
|-- styles.css
|-- script.js
|-- Jenkinsfile
|-- README.md
The exact filenames may vary, but index.html should remain the static entry point.

HTML responsibilities
Page structure.
Table container.
Add/edit modal or form.
Confirmation controls.
Import/export controls.
Accessible labels and headings.
CSS responsibilities
Page layout.
Table styling.
Modal/dialog styling.
Validation and success states.
Responsive behavior.
Print styling.
JavaScript responsibilities
Define and validate the timetable data model.
Render the timetable.
Open and populate the editor.
Add, edit, and delete entries.
Save to and load from localStorage.
Reset to the default schedule.
Import and export JSON.
Display success and error feedback.
Storage key
textweeklyTimetableData
The key should be documented in one JavaScript constant.

Browser APIs
localStorage.getItem()
localStorage.setItem()
JSON.parse()
JSON.stringify()
File API for JSON import
Blob and object URL for JSON export
Native <dialog> or a beginner-friendly modal alternative
Storage fallback
If localStorage is unavailable:

Display an “changes cannot be saved” warning.
Allow temporary in-memory editing for the current session.
Continue to render the default timetable.
---

12. Data structure
Timetable object
json{
  "version": 1,
  "days": [
    {
      "name": "Monday",
      "periods": [
        { "period": "9-10 AM", "subject": "Java" },
        { "period": "10-11 AM", "subject": "DBMS" },
        { "period": "11-12 PM", "subject": "OS" },
        { "period": "12-1 PM", "subject": "Lunch" }
      ]
    }
  ]
}
Compact alternative
json{
  "version": 1,
  "timetable": {
    "Monday": {
      "9-10 AM": "Java",
      "10-11 AM": "DBMS",
      "11-12 PM": "OS",
      "12-1 PM": "Lunch"
    }
  }
}
The compact structure is easier for beginners but should remain strictly documented.

JavaScript example
javascriptconst PERIODS = [
  "9-10 AM",
  "10-11 AM",
  "11-12 PM",
  "12-1 PM"
];

const DEFAULT_TIMETABLE = {
  Monday: {
    "9-10 AM": "Java",
    "10-11 AM": "DBMS",
    "11-12 PM": "OS",
    "12-1 PM": "Lunch"
  },
  Tuesday: {
    "9-10 AM": "Python",
    "10-11 AM": "Java",
    "11-12 PM": "CN",
    "12-1 PM": "Lunch"
  },
  Wednesday: {
    "9-10 AM": "DBMS",
    "10-11 AM": "OS",
    "11-12 PM": "Java",
    "12-1 PM": "Lunch"
  },
  Thursday: {
    "9-10 AM": "CN",
    "10-11 AM": "Python",
    "11-12 PM": "DBMS",
    "12-1 PM": "Lunch"
  },
  Friday: {
    "9-10 AM": "OS",
    "10-11 AM": "Java",
    "11-12 PM": "Python",
    "12-1 PM": "Lunch"
  },
  Saturday: {
    "9-10 AM": "Lab",
    "10-11 AM": "Lab",
    "11-12 PM": "Sports",
    "12-1 PM": "Lunch"
  }
};
Data rules
Days must be strings.
Subjects must be strings.
Period keys must match the supported period names.
Subject values may be empty after deletion.
Subject values must not contain only whitespace.
Subject values must not exceed 50 characters.
Imported objects must use supported day and period keys.
Unknown properties should be ignored or rejected.
---

13. Error handling and validation
Validation requirements
Error	Validation	User message
Empty subject	Trim and reject	“Enter a subject or activity.”
Subject too long	Maximum 50 characters	“Subject must be 50 characters or fewer.”
Missing day	Day must be one of Monday–Saturday	“Select a valid day.”
Missing period	Period must be one of four supported periods	“Select a valid period.”
Invalid JSON	Parse must succeed	“This file does not contain valid timetable JSON.”
Missing fields	All required days or period keys must exist	“The imported timetable is missing required schedule fields.”
Unsupported version	Version must be supported	“This timetable format is not supported.”
Storage unavailable	Catch storage exception	“Changes cannot be saved in this browser.”
Corrupted storage	Fall back to default schedule	“Saved timetable data could not be loaded. The default timetable was restored.”
Import overwrite	Require confirmation	“Replacing the saved timetable cannot be undone.”
Safe rendering
Use text APIs rather than HTML injection:

javascriptcell.textContent = subject;
Do not add imported or user-entered values using innerHTML.

Storage errors
Wrap localStorage operations in try/catch.
Do not assume storage operations always succeed.
Keep the in-memory timetable usable after a storage failure.
Report whether changes are temporary or persistent.
Import errors
Read the file as text.
Parse it safely.
Validate the complete structure before replacing the timetable.
If validation fails, retain the existing schedule.
Do not execute imported JavaScript or HTML.
---

14. Project milestones and timeline
Week 1: Requirements and structure
Milestones

Finalize timetable data structure.
Create wireframes.
Confirm the default schedule.
Add or improve semantic HTML structure.
Add separate CSS and JavaScript files.
Deliverables

Updated index.html.
Initial styles.css.
Data structure documented in code.
Default schedule constants.
Exit criterion

The existing schedule renders from JavaScript rather than repeated table markup.
---

Week 2: Core editor
Milestones

Implement table rendering.
Implement edit form.
Implement add/edit behavior.
Implement clear/delete behavior.
Add confirmation dialogs.
Deliverables

Working form.
Add/edit/clear interactions.
Basic field validation.
Exit criterion

A user can change every existing timetable cell in the browser.
---

Week 3: Persistence and feedback
Milestones

Implement localStorage.
Load saved data on startup.
Implement reset.
Implement success and error feedback.
Implement JSON import/export.
Test corrupted data and storage failures.
Deliverables

Persisted timetable.
Reset flow.
JSON backup and restore.
Error-handling states.
Exit criterion

Saved changes survive refresh and malformed data does not crash the application.
---

Week 4: Testing and release
Milestones

Responsive testing.
Browser testing.
Accessibility review.
Jenkins artifact verification.
Documentation and demo.
Deliverables

Tested static application.
Updated Jenkins artifact configuration.
README and usage instructions.
Final report and presentation.
Exit criterion

Acceptance criteria pass.
The static project and Jenkins pipeline both use the final files.
---

15. Success metrics and KPIs
KPI	Target
Task completion rate	At least 90% of test users complete edit/save without assistance
Save persistence	100% of valid saved entries survive refresh in supported browsers
Invalid input rejection	100% of whitespace and over-length values are rejected
Storage failure handling	100% of storage exceptions produce a visible fallback message
Default schedule accuracy	100% of verified default cells match index.html
Time to update an entry	30 seconds or less for an experienced user
Mobile readability	No clipped timetable content at 320-pixel width
Browser compatibility	Core workflows pass in Chrome and Edge
Import validation	100% of malformed JSON attempts leave the existing timetable unchanged
Reset accuracy	100% of reset tests restore all 24 default period values
Additional usability metrics
Percentage of testers who find the edit action immediately.
Percentage who understand delete confirmation.
Percentage who successfully locate reset.
Percentage who can restore a timetable using JSON export/import.
Number of validation-related support questions during testing.
---

16. Acceptance criteria
Default timetable
The application renders all six existing weekdays.
The application renders all four existing periods.
The default cells match the schedule in index.html.
The default timetable appears when no saved schedule exists.
Add/edit functionality
A user can enter a subject.
A user can edit an existing subject.
A whitespace-only subject is rejected.
A subject longer than 50 characters is rejected.
A valid subject updates the table immediately.
The update remains visible after refresh.
Delete functionality
A user can clear a timetable entry.
The user receives a confirmation before clearing.
The cleared cell is either empty or displays “Free.”
The deletion remains visible after refresh.
Persistence
Valid timetable data is written to localStorage.
Saved data is read on reload.
Corrupted data falls back safely to the default timetable.
Storage failures display an understandable message.
Reset
Reset requires confirmation.
Reset restores all 24 default period values.
Reset updates the stored timetable.
Canceling reset leaves the timetable unchanged.
Import/export
Export downloads valid JSON.
Import accepts a valid exported file.
Import rejects malformed or unsupported JSON.
Import does not overwrite data until confirmed.
Accessibility and responsiveness
The table has readable header associations.
Form controls have labels.
Validation messages are visible and programmatically associated where appropriate.
Primary actions are keyboard accessible.
The layout remains usable at 320 pixels without page-level horizontal overflow.
Jenkins compatibility
The project remains deployable as static files.
Jenkins archiving includes the final HTML, CSS, and JavaScript files.
Missing JavaScript or stylesheet files are detected by pipeline tests.
---

17. Risks and dependencies
Risk or dependency	Likelihood	Impact	Mitigation
Browser storage is cleared or unavailable	Medium	Medium	Validate data and provide a clear fallback warning
Schedules are device-specific	High	Medium	Explain that data is local; provide JSON export/import
Malformed JSON corrupts state	Medium	High	Validate structure before replacing data
Imported HTML or script is unsafe	Low	High	Use text rendering and strict field validation
Responsive table becomes unreadable	Medium	Medium	Use mobile cards or controlled horizontal scrolling
No shared timetable between users	High	Medium	State that shared schedules require a future backend
Large timetable makes localStorage less convenient	Low	Medium	Keep the schema small and support JSON backup
Jenkins archives outdated files	Medium	Medium	Package all final static assets explicitly
Browser compatibility differences	Low	Medium	Test modern Chrome and Edge first
Scope increases with multi-user needs	Medium	High	Keep authentication and remote synchronization out of scope
Simple UX overwhelms beginner users	Medium	Medium	Limit initial controls to edit, clear, reset, export, and import
Dependencies
Modern browser with JavaScript enabled.
Browser support for localStorage.
Jenkins configured to archive static files.
Optional Jenkins deployment path for the final static output.
Manual testing across desktop and mobile widths.
---

18. Out-of-scope features
The following are excluded from this proposal:

Backend server or database.
User accounts or authentication.
Multi-user schedule sharing.
Cloud synchronization.
Real-time collaborative editing.
Role-based permissions.
School or timetable administration accounts.
Automatic subject scheduling.
Conflict detection or room allocation.
Integration with Google Calendar or Microsoft 365.
Mobile applications for iOS or Android.
Notifications or reminders.
Attendance tracking.
Teacher and classroom assignment.
Server-side API or REST service.
Multi-language interface.
Version history or undo history.
Complex drag-and-drop schedule creation.
Artificial intelligence schedule recommendations.
Advanced calendar import/export such as iCal.
Server-side Jenkins deployment configuration beyond static artifact packaging.
These features would require additional infrastructure and are not necessary for the first version of the Custom Timetable Editor.