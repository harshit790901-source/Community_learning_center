# Oakwood Community Learning Center — Staff Portal

A beginner-friendly, responsive web application for community learning center staff to manage **learners**, **classes**, **daily attendance**, and **volunteer instructors** without needing a server or build step.

## How to Open and Use

1. Open [index.html](index.html) directly in any modern web browser (Chrome, Edge, Firefox, or Safari), or serve the folder with any static web server.
2. Explore the 5 main sections from the left sidebar (desktop) or bottom bar (mobile):
   - **Dashboard**: View total learners, classes running, today's attendance rate, active volunteers, an interactive staff reminders checklist, and recent updates.
   - **Learners**: Search and filter learners, view full profiles (including attendance summary), enroll new learners, edit profiles, or remove records.
   - **Classes**: Create and edit classes with subjects, schedules, rooms, assigned volunteer instructors, and learner rosters.
   - **Attendance**: Pick a class and date, mark each learner **Present**, **Late**, or **Absent** (or use **Mark All Present**), save with confirmation, and view session summaries.
   - **Volunteers**: Manage volunteer instructors, contact details, teachable subjects, availability, and assigned classes.
3. All edits are saved automatically in your browser's `localStorage`. You can download a JSON backup via **Export backup** or restore the initial demo records via **Reset sample data**.

## Project Structure (Backend-Ready)

```text
community-learning-center/
├── index.html                  # App shell, navigation, accessible modal & toast containers
├── css/
│   └── styles.css              # Warm, accessible palette & responsive desktop/mobile layout
└── js/
    ├── data/
    │   └── sampleData.js       # Realistic initial sample dataset (relative to today's date)
    ├── services/
    │   └── dataService.js      # Single storage & relationship sync layer (swap to fetch() later)
    ├── utils/
    │   └── dom.js              # HTML escaping, date formatting, modal dialog, toast helpers
    ├── views/
    │   ├── dashboardView.js    # Dashboard summary, reminders, and activity updates
    │   ├── learnersView.js     # Learner directory, search/filter, profile & form modals
    │   ├── classesView.js      # Class cards, roster modal, create/edit forms
    │   ├── attendanceView.js   # Roll call marking, summary metrics, recent sessions
    │   └── volunteersView.js   # Volunteer directory, status filters, create/edit forms
    └── app.js                  # Routing, keyboard accessibility, backup/reset handlers
```

### Adding a Backend Later

All data reads and writes go through `CLC.dataService` in `js/services/dataService.js`. To connect a backend API (such as Node/Express, FastAPI, Supabase, or Firebase):
1. Update the methods in `js/services/dataService.js` (`getLearners`, `saveLearner`, `saveClass`, `saveAttendanceSession`, etc.) to perform `fetch()` calls to your API endpoints.
2. Convert those calls and view render hooks to `async/await`.
3. Keep `js/views/` and `css/styles.css` unchanged.
